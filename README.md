# Cloud Resume Challenge — v1: Serverless on Google Cloud

This repo is the **first version** of my [Cloud Resume Challenge](https://cloudresumechallenge.dev/) site:
a resume website with a serverless visitor counter, built on Google Cloud and fully defined in Terraform.

> **Status: archived.** In May 2026 I migrated the site to a Synology NAS that I run as a private cloud.
> - Live site: **https://wesleyjeantyresume.com**
> - Current version (v2): **[Sley530/resume](https://github.com/Sley530/resume)**
> - The full story, including why I moved: **[Building my resume twice: Google Cloud serverless → Synology private cloud](https://wesleyjeantyresume.com/notes/resume-migration)**

## Architecture

The website and the visitor-counter API took two separate paths:

```
Website
  Visitor ──▶ Cloudflare (DNS, edge cache) ──▶ Global external load balancer (static IP)
                                                    │
                                                    ▼
                                    Backend bucket + Cloud CDN ──▶ Cloud Storage bucket
                                                                   (HTML, CSS, JS, PDF)

Visitor counter API
  Browser JS ──▶ Cloud Functions (2nd gen, Python 3.12) ──▶ Firestore (Native, nam5)
                 runs on Cloud Run · scales 0–5 · 256 MB      via least-privilege service account
```

| Layer | Service | Details |
| --- | --- | --- |
| Static hosting | Cloud Storage | Public bucket in `us-east1`; Terraform uploads every file in `frontend/` with the right content type |
| CDN / routing | Cloud CDN + global external load balancer | CDN-enabled backend bucket, URL map, HTTP proxy and a reserved global IP |
| Edge | Cloudflare | DNS and caching in front of the load balancer; code files get short cache headers so changes show up quickly |
| API | Cloud Functions (2nd gen) | `visitor_counter` in `backend/api/main.py`: site visits, blog views and blog reactions |
| Database | Firestore (Native mode) | `nam5` multi-region |
| Identity | IAM | The function runs as a dedicated service account granted only `roles/datastore.user` (Firestore read/write) |
| Build | Cloud Build + Artifact Registry | Terraform zips `backend/api`, uploads it to a source bucket, and Cloud Functions builds it |

## Infrastructure as code and deployment

Everything in Google Cloud is created by Terraform in [`gcp/`](gcp/): buckets, CDN, load balancer, the APIs it
needs, Firestore, the service account and its role, and the function itself.

Deployment runs through Ansible so no long-lived cloud key sits on disk:

```bash
cd gcp
./bin/deploy        # → ansible-playbook playbooks/deploy.yml --ask-vault-pass
```

The playbook:
1. decrypts the deployer's service-account key from **Ansible Vault** and writes it with `0600` permissions,
2. runs `terraform init` and `terraform apply` with that key,
3. **deletes the key file** when it's done.

Setup steps (APIs, deployer service account, vault and `terraform.tfvars`) are in [`gcp/README.md`](gcp/README.md).
Keys, Terraform state, `terraform.tfvars` and vault secrets are all git-ignored.

## API

One HTTP function, routed by path. CORS headers are added on every response, since the site and the function
are on different origins.

| Path | GET | POST |
| --- | --- | --- |
| `/` | Site visitor count | Increment visitor count |
| `/blog` | Blog view count | Increment blog views |
| `/interactions` | All reaction counts | Add or remove a reaction (`{"postId", "type", "action"}`) |

## Tests

Unit tests in [`backend/tests/`](backend/tests/) mock the Firestore client, so they run without a Google Cloud
project:

```bash
pip install -r backend/api/requirements.txt pytest
pytest backend/tests
```

## Repository layout

```
frontend/   Static site (HTML/CSS/JS), certificates and photos
backend/    Cloud Function source (api/) and unit tests (tests/)
gcp/        Terraform (main.tf, variables.tf, outputs.tf), Ansible playbook, deploy script
```

## What I took from v1

- **Infrastructure as code** made the whole environment reproducible and easy to reason about. It also made the
  later migration straightforward, because I knew exactly what I was replacing.
- **Serverless trade-offs are real:** a cold function took 100–200 ms to answer the first request and costs
  were usage-based. For a small, always-on personal site, self-hosting on hardware I already own turned out to
  be the better fit. The v2 API answers in 5–20 ms.
- **Secrets handling matters even on small projects.** Vault-encrypted keys that are deleted after each run beat a
  key file left on a laptop.

## Contact

**Paul-Wesley Jeanty**: IT Escalations Associate · Cloud, AI & Endpoints
[wesleyjeantyresume.com](https://wesleyjeantyresume.com) ·
[LinkedIn](https://www.linkedin.com/in/sley530/) ·
[GitHub](https://github.com/Sley530)
