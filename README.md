# postgres

Baynaro PostgreSQL runtime.

PostgreSQL is the source of truth for CRM/auth/business data. Keep the real credentials in `baynaro/infra` through SOPS; this repo only defines runtime manifests.

## Runtime

- Image: `postgres:18.4-alpine`
- Kubernetes namespace: `backend`
- StatefulSet: `postgres`
- Service: `postgres.backend.svc.cluster.local:5432`
- PVC: `postgres-data-postgres-0`
- Database: `auth`
- Secret: `postgres-auth`
- Secret keys: `username`, `password`

The Kubernetes names intentionally match the previous infra-managed deployment so the existing PVC is reused.

## Local Run

```bash
cp .env.example .env
docker compose up -d
docker compose exec postgres pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

## Kubernetes

Create the real Secret outside this repo:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl -n backend create secret generic postgres-auth \
  --from-literal=username=auth \
  --from-literal=password="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -k k8s
kubectl -n backend rollout status statefulset/postgres --timeout=180s
```

`k8s/secret.example.yaml` is documentation only. Do not apply it directly.

## Backup

Manual logical backup:

```bash
kubectl -n backend exec statefulset/postgres -- \
  sh -ec 'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -U "$POSTGRES_USER" -d auth --format=custom' > auth.dump
```

Manual restore into an existing database:

```bash
kubectl -n backend exec -i statefulset/postgres -- \
  sh -ec 'PGPASSWORD="$POSTGRES_PASSWORD" pg_restore -U "$POSTGRES_USER" -d auth --clean --if-exists' < auth.dump
```

Do not delete `postgres-data-postgres-0` unless the data has been backed up and the restore path has been tested.
