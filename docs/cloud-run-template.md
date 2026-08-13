# Cloud Run Mapping

This document details how environment variables and secrets used in local container execution map to Google Cloud Run deployments.

## Local vs. Cloud Run Configuration Mapping

| Environment Variable | Type | Local Execution (`docker run`) | Cloud Run Execution (`gcloud run deploy`) |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Non-secret Config | Defined in `.env` file passed via `--env-file .env` | Injected via `--set-env-vars DATABASE_URL="..."` |
| `LOG_LEVEL` | Non-secret Config | Defined in `.env` file passed via `--env-file .env` | Injected via `--set-env-vars LOG_LEVEL="info"` |
| `PORT` | Container Config | Optional in `.env` (defaults to 3000) | Automatically provided by Cloud Run runtime |
| `API_KEY` | Secret | Passed at runtime via `-e API_KEY="..."` or secret store | Injected from Secret Manager via `--set-secrets` |

---

## 1. Non-Secret Configuration Variables

Non-secret configuration variables change between environments (development, staging, production) but do not contain sensitive data.

- **`DATABASE_URL`**: Connection string pointing to the environment-specific database instance.
- **`LOG_LEVEL`**: Controls logging verbosity (`info`, `debug`, `error`).

### Cloud Run Deployment Command:
```bash
gcloud run deploy envlab-service \
  --image gcr.io/my-project/envlab:latest \
  --region us-central1 \
  --set-env-vars DATABASE_URL="postgres://dbuser:dbpass@10.0.0.5:5432/production_db",LOG_LEVEL="info"
```

---

## 2. Secrets Management

Sensitive values must **never** be hardcoded in a `Dockerfile` or committed to git repositories. On Cloud Run, secrets are managed securely using **Google Secret Manager**.

- **`API_KEY`**: External API credential or authentication token.

### Steps to manage secrets on Cloud Run:

1. **Create secret in Secret Manager:**
   ```bash
   gcloud secrets create app-api-key --data-file=- <<< "super-secret-key-value"
   ```

2. **Grant Secret Manager Secret Accessor role to the Cloud Run service account:**
   ```bash
   gcloud secrets add-iam-policy-binding app-api-key \
     --member="serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
     --role="roles/secretmanager.secretAccessor"
   ```

3. **Deploy to Cloud Run referencing the secret:**
   ```bash
   gcloud run deploy envlab-service \
     --image gcr.io/my-project/envlab:latest \
     --region us-central1 \
     --set-env-vars DATABASE_URL="postgres://dbuser:dbpass@10.0.0.5:5432/production_db",LOG_LEVEL="info" \
     --set-secrets API_KEY=app-api-key:latest
   ```

---

## Summary of Key Principles

1. **One Image, Many Environments**: The container image artifact remains byte-for-byte identical across dev, staging, and prod.
2. **Runtime Injection**: All environment configuration is injected at container startup.
3. **Zero Secrets in Dockerfile**: Secrets are stored in Secret Manager and bound to containers at runtime via `--set-secrets`.
