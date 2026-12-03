# tmdt-gitops

Repo GitOps cho hệ thống TMDT, triển khai trên Kubernetes bằng **ArgoCD** + **Kustomize** (base/overlay).

## Thành phần hệ thống

| Service    | Image                    | Port | Ghi chú                                                 |
|------------|--------------------------|------|---------------------------------------------------------|
| Frontend   | `huygiaton204/fe-tmdt`   | 80   | Nginx SPA, gọi API qua prefix `/api`                    |
| Backend    | `huygiaton204/be-tmdt`   | 5000 | Node.js/Express + Prisma (`npx prisma migrate deploy` ở initContainer), health check `/api/health` |
| PostgreSQL | `postgres:16-alpine`     | 5432 | StatefulSet + PVC (`5Gi` staging, `20Gi` production, volumeClaimTemplates + StorageClass `local-path-retain`)    |
| Ingress    | NGINX Ingress            | 80   | `/api` -> `backend:5000`, `/` -> `frontend:80`          |

## Cấu trúc thư mục

```text
tmdt-gitops/
├── argocd/                     # AppProject + Application (staging & production)
├── apps/                       # Base manifests dùng chung
│   ├── frontend/
│   ├── backend/
│   ├── postgresql/
│   └── ingress/
├── environments/               # Overlays theo từng môi trường
│   ├── staging/
│   └── production/
└── README.md
```

| Môi trường | Namespace         | Image tag | Replicas | Ingress Host                | Sync ArgoCD |
|------------|-------------------|-----------|----------|-----------------------------|-------------|
| staging    | `tmdt-staging`    | `develop` | 1        | `staging.tmdt.local`  | Tự động     |
| production | `tmdt-production` | `latest`  | 2        | `tmdt.local`                | Thủ công    |

## Yêu cầu

- Kubernetes cluster + `kubectl`
- [ArgoCD](https://argo-cd.readthedocs.io/) cài trong namespace `argocd`
- [Sealed Secrets controller](https://github.com/bitnami-labs/sealed-secrets) + CLI `kubeseal`
- NGINX Ingress Controller

## Chuẩn bị cluster (làm 1 lần)

```bash
# StorageClass Retain cho PostgreSQL (cluster-scoped, không qua ArgoCD)
kubectl apply -f cluster/storageclass-retain.yaml

# Repo private: thêm credential cho ArgoCD (PAT), không commit vào Git
argocd repo add https://github.com/huygiaton2011-bit/tmdt-gitops.git --username <user> --password <PAT>
```

Truy cập qua NodePort Ingress (HTTP 30426). Thêm vào file hosts trên Windows:

```text
192.168.10.11  staging.tmdt.local tmdt.local
```

- Staging: http://staging.tmdt.local:30426
- Production: http://tmdt.local:30426

## Kiểm tra Kustomize manifest

```bash
kubectl kustomize environments/staging
kubectl kustomize environments/production
```

## Tạo Sealed Secrets

Cả hai file `environments/staging/sealed-secrets.yaml` và `environments/production/sealed-secrets.yaml` hiện chứa placeholder. Hãy mã hóa lại bằng `kubeseal` trước khi deploy:

```bash
NS=tmdt-staging          # hoặc tmdt-production
DIR=environments/staging # hoặc environments/production
DB_USER=tmdt
DB_PASS='<strong-password>'

{
  kubectl create secret generic postgresql-secret -n "$NS" \
    --from-literal=POSTGRES_USER="$DB_USER" \
    --from-literal=POSTGRES_PASSWORD="$DB_PASS" \
    --dry-run=client -o yaml | kubeseal --format yaml
  echo "---"
  kubectl create secret generic backend-secret -n "$NS" \
    --from-literal=DATABASE_URL="postgresql://${DB_USER}:${DB_PASS}@postgresql:5432/ecommerce_db?schema=public" \
    --from-literal=JWT_ACCESS_SECRET='<jwt-access-secret>' \
    --from-literal=JWT_REFRESH_SECRET='<jwt-refresh-secret>' \
    --from-literal=CLOUDINARY_CLOUD_NAME='<cloudinary-name>' \
    --from-literal=CLOUDINARY_API_KEY='<cloudinary-key>' \
    --from-literal=CLOUDINARY_API_SECRET='<cloudinary-secret>' \
    --from-literal=VNPAY_TMN_CODE='<vnpay-tmn-code>' \
    --from-literal=VNPAY_HASH_SECRET='<vnpay-hash-secret>' \
    --dry-run=client -o yaml | kubeseal --format yaml
} > "$DIR/sealed-secrets.yaml"
```

## Triển khai bằng ArgoCD

```bash
kubectl apply -f argocd/project.yaml
kubectl apply -f argocd/staging-apps.yaml
kubectl apply -f argocd/production-apps.yaml
```

- **Staging**: tự động sync (`prune: true`, `selfHeal: true`) khi có thay đổi trên nhánh `main` của repo này.
- **Production**: sync thủ công qua ArgoCD UI hoặc `argocd app sync tmdt-production`.
