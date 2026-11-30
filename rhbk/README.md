# Red Hat build of Keycloak

Both Kustomize paths deploy to the `rhbk` namespace:

- `rhbk/postgresql/` provisions a single-instance CloudNativePG PostgreSQL 16
  cluster with a 2 GiB `gp3-csi` volume and a database NetworkPolicy.
- `rhbk/` deploys the Keycloak custom resource and the OpenShift Route.

## Cluster prerequisites

Install both Operators from the catalog and make sure they watch `rhbk`.
Use an RHBK Operator version that serves `k8s.keycloak.org/v2beta1`, such as
26.6, and a CloudNativePG Operator that serves `postgresql.cnpg.io/v1`.

CloudNativePG creates the `keycloak` database and its `keycloak` owner.
RHBK connects to the `rhbk-postgresql-rw` Service using the generated
`rhbk-postgresql-app` Secret. OpenShift generates the `rhbk-service-tls`
Secret for the RHBK Service. The Route uses the cluster's ingress certificate.

## Restore and sync

1. Sync only `rhbk/postgresql/` as its own Argo CD application, or provision
   it with `oc apply -k rhbk/postgresql`. Wait for the database cluster with
   `oc -n rhbk wait --for=condition=Ready cluster/rhbk-postgresql --timeout=5m`.
   CloudNativePG reports readiness once the empty database is available.
2. Restore the verified RH SSO archive into the empty `keycloak` database
   before syncing `rhbk/`. Get the primary pod with
   `oc -n rhbk get cluster rhbk-postgresql -o jsonpath='{.status.currentPrimary}'`.
   Run `pg_restore` in its `postgres` container through `oc exec`. Connect on
   the local socket as `postgres` and restore with `--role=keycloak
   --dbname=keycloak --single-transaction --exit-on-error --no-owner --no-acl`.
   For the PostgreSQL 10 archive, use a restore list that omits creation of
   the existing `public` schema and `plpgsql` extension, including the
   extension comment. Confirm that `public.realm` contains `master` and
   `vllm`, and verify the restored clients before continuing.
3. Manually register and sync the `rhbk/` application in Argo CD after the
   restore has been verified. RHBK upgrades the restored schema on first
   startup. Get the hostname with
   `oc -n rhbk get route rhbk -o jsonpath='{.spec.host}'`. Verify the
   `/auth/realms/vllm/.well-known/openid-configuration` issuer and sign in at
   `/auth/admin/master/console/` with a restored admin account.

For a live cutover, restore a fresh archive taken after writes to RH SSO stop.
Keep the archive and cluster credentials outside Git.
