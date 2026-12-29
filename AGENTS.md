# AGENTS.md: mlops-pipeline-lab

## Project Overview

A production-grade MLOps deployment pipeline that takes a pre-trained HuggingFace model, containerizes it with security hardening, deploys it to Kubernetes via GitOps, and instruments it with full observability. Demonstrates infrastructure engineering discipline applied to ML workloads — not model building, but everything around operating a model in production.

**Portfolio narrative:** "The same infrastructure rigor I apply to traditional workloads — container hardening, CI/CD automation, GitOps deployment, observability, policy enforcement — applied to AI/ML serving infrastructure."

## Git Conventions

- **Do NOT add co-author trailers to commits.** No `Co-authored-by` lines. Just write clean conventional commits.
- Use conventional commit format: `feat:`, `fix:`, `docs:`, `ci:`, `chore:`, etc.
- Keep commits atomic and descriptive.

## Architecture

### Model Serving Layer
- FastAPI application wrapping a small HuggingFace model (sentiment analysis or text classification)
- Must run on CPU only — no GPU dependencies
- Expose REST API endpoints: `/predict`, `/health`, `/metrics`
- Prometheus metrics instrumented directly in the app (request latency histograms, prediction counters, error counters)

### Container Build
- Multi-stage build with a pinned Python 3.13 slim builder and pinned Python
  3.13 distroless nonroot runtime
- Install PyTorch from the official CPU-only index; CUDA dependencies do not
  belong in this image
- Bake the model into the image and keep runtime inference offline
- Non-root execution
- Trivy vulnerability scanning integrated into CI
- Syft SBOM generation as build artifact
- Push to GitHub Container Registry (ghcr.io)

### CI and publication
- `.github/workflows/ci.yml` runs on PRs targeting `main` and pushes to `main`.
  It lints and tests the app, builds the image, blocks on CRITICAL Trivy
  findings and uploads the Syft SBOM.
- Only pushes to `main` publish the short SHA and `latest` tags to GHCR.
- `.gitlab-ci.yml` is a reference configuration.

### GitOps deployment
- `argocd/application.yml` configures Argo CD to reconcile `k8s/` on
  `main` into the local K3s cluster's `ml-serving` namespace. Publishing an
  image alone leaves the Deployment's pod template unchanged.
- Check the repository and image names before a rollout. CI derives
  `ghcr.io/halcyonops/mlops-pipeline-lab` from the current repository.
  The Argo CD source, `k8s/deployment.yml` image and
  `policies/require-scan.yml` registry rule still point to R055LE.

### Observability Stack
- Prometheus: scrape FastAPI app metrics + K8s cluster metrics
- Grafana: pre-built dashboards for model serving (request latency, throughput, error rate, prediction distribution)
- Loki: log aggregation from the model serving pods
- All deployed via Helm charts or manifests in `monitoring/`

### Policy Enforcement
- Kyverno checks the image registry, SBOM annotation, non-root execution
  and resource limits. Verify scan results and the SBOM artifact in CI.
- Ties directly to the container-hardening-lab project narrative

## Directory Structure

```
mlops-pipeline-lab/
├── AGENTS.md
├── README.md
├── LICENSE (MIT)
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitlab-ci.yml
├── app/
│   ├── main.py              # FastAPI application
│   ├── model.py              # HuggingFace model loading/inference
│   ├── metrics.py            # Prometheus instrumentation
│   ├── requirements.txt
│   └── tests/
│       └── test_api.py
├── docker/
│   └── Dockerfile            # Multi-stage hardened build
├── k8s/
│   ├── namespace.yml
│   ├── deployment.yml
│   ├── service.yml
│   ├── ingress.yml
│   └── hpa.yml
├── argocd/
│   └── application.yml       # ArgoCD app definition
├── monitoring/
│   ├── prometheus/
│   │   └── values.yml        # Helm values or config
│   ├── grafana/
│   │   ├── values.yml
│   │   └── dashboards/
│   │       └── model-serving.json
│   └── loki/
│       └── values.yml
├── policies/
│   ├── require-scan.yml
│   ├── require-sbom.yml
│   ├── require-nonroot.yml
│   └── require-resource-limits.yml
└── docs/
    ├── setup.md              # Local K3s + tooling setup
    ├── pipeline.md           # CI/CD walkthrough
    └── architecture.md       # System design diagram/explanation
```

## Tech Stack

- **Language:** Python 3.12+ locally and in CI; Python 3.13 in the image
- **Framework:** FastAPI + Uvicorn
- **ML:** HuggingFace Transformers (small CPU model, e.g. `distilbert-base-uncased-finetuned-sst-2-english`)
- **Container:** Docker, Python 3.13 slim builder, Python 3.13 distroless runtime
- **Registry:** GitHub Container Registry (ghcr.io)
- **CI/CD:** GitHub Actions (primary), GitLab CI (reference config)
- **Kubernetes:** K3s (local)
- **GitOps:** ArgoCD
- **Monitoring:** Prometheus, Grafana, Loki
- **Security:** Trivy (vuln scan), Syft (SBOM), Kyverno (policy)
- **IaC:** Kubernetes manifests (YAML), Helm where appropriate

## Maintenance and validation

- Follow `docs/setup.md` for local setup. From the repo root in a Python
  3.12 virtual environment, mirror the CI checks with
  `pip install -r app/requirements.txt ruff`, `ruff check app/` and
  `pytest app/tests/ -v`. Prediction tests may download the model on first use.
- For container changes, run `docker build -f docker/Dockerfile -t sentiment-api:local .`
  and check the scan and SBOM in CI. See `docs/pipeline.md` for the release flow.
- For manifest changes, compare the Deployment with the policies in
  `policies/`. Check Argo CD sync and workload health separately after an
  approved rollout.

## Key Constraints

- Everything must run locally on WSL/K3s — no cloud costs
- CPU-only model inference — no GPU requirements
- Keep the ML model simple; the infrastructure is the point
- GHCR for public visibility — anyone can pull and verify
- README should clearly explain what this demonstrates and why it matters for production ML serving

## Relationship to Other Projects

- **container-hardening-lab**: This project reuses the same hardening patterns (Trivy, Syft, non-root, distroless). Cross-reference in README.
- **Future: ml-security-scanner-lab (planned)**: Will extend into model supply chain security — scanning ML artifacts the way Iron Bank scans container images.
