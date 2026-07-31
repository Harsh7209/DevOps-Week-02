# DevOps Week 02 — Course Projects & Exercises

[![Repo](https://img.shields.io/badge/repo-Harsh7209%2FDevOps--Week--02-blue?style=flat-square)](https://github.com/Harsh7209/DevOps-Week-02)
[![License](https://img.shields.io/badge/license-ADD--LICENSE-lightgrey?style=flat-square)](#license)
[![Issues](https://img.shields.io/github/issues/Harsh7209/DevOps-Week-02?style=flat-square)](https://github.com/Harsh7209/DevOps-Week-02/issues)


A curated repository for the "DevOps - Week 02" exercises and mini-projects created by Harsh7209. This repo contains learning labs, CI/CD demos, infrastructure snippets, and notes that demonstrate core DevOps concepts covered in the second week of the course.

This README is written to be a friendly, copy-paste-ready reference for reviewers, instructors, and future-you.

---

Table of Contents

- Project overview
- Goals
- Repo contents / structure
- Quick start
- Local development & examples
- CI / Tests
- Troubleshooting & tips
- Contributing
- Roadmap
- License & credits

---

Why this repo exists

This repository captures the artifacts and exercises completed during the second week of a DevOps course: containerization, basic CI pipelines, infrastructure-as-code examples, and configuration templates. It is intentionally small, didactic, and easy to re-run locally.

Goals for Week 02

- Practice containerizing a simple app (Dockerfile)
- Create a basic CI pipeline (GitHub Actions or similar)
- Explore configuration management and environment parity
- Write repeatable, documented steps so others can reproduce the exercises


Repository structure

```text
DevOps-Week-02/
├─ README.md                # <- you are here
├─ app/                     # sample application (if present)
│  ├─ Dockerfile
│  └─ src/
├─ infra/                   # infrastructure snippets (terraform/ansible/...)
├─ .github/                 # workflows (CI / CD) and issue templates
├─ scripts/                 # helper scripts to build/run/test locally
└─ notes/                   # markdown notes and class exercises
```

If any of these folders are missing right now, they may be added as you progress through the exercises.

Quick start (clone, build, run)

1. Clone the repository

```bash
git clone https://github.com/Harsh7209/DevOps-Week-02.git
cd DevOps-Week-02
```

2. Inspect the repo layout

```bash
tree -a -L 2  # or `ls -la` on systems without tree
```

3. If an example app exists under app/, build and run it with Docker

```bash
# from repo root
cd app
# build image (replace app-name as needed)
docker build -t devops-week02-app .
# run container
docker run --rm -p 8080:8080 devops-week02-app
```

Open http://localhost:8080 (or the port the app exposes) to see the running app.

Local development & examples

- Dockerfile: shows how to containerize the sample app with a small, cache-friendly build
- scripts/ci-local.sh: simple script to run the same checks locally that CI will run (lint, tests, build)
- infra/: contains small, focused IaC examples. Read the README inside infra/ for the provider-specific steps.

CI / Tests

This repo is intended to demonstrate a minimal continuous integration setup. If `.github/workflows` contains workflows, they will run automatically on PRs and pushes.

A typical pipeline for these exercises includes:
- static analysis / lint
- build (container image)
- lightweight unit tests
- optional integration smoke tests

To run an approximation locally:

```bash
# run lint
./scripts/lint.sh
# run tests
./scripts/test.sh
# build artifact
./scripts/build.sh
```

Troubleshooting & tips

- Missing Docker? Install Docker Desktop or Docker Engine for your OS.
- CI fails with permissions? Ensure secrets are configured in GitHub Actions if workflows rely on them.
- Port conflict when running containers? Pick a different host port (e.g., -p 9090:8080)

Contributing

Contributions are welcome — this repo is mainly a personal learning workspace but it benefits from suggestions and corrections.

Please follow these guidelines:

1. Fork the repository.
2. Create a branch named feature/<short-description> or fix/<issue-id>.
3. Add tests or documentation when making functional changes.
4. Open a pull request and describe the change concisely.

For quick issues or ideas, open an issue in the repository and tag it with appropriate labels.

Roadmap (ideas)

- Add a minimal web app (Node/Python/Go) if not present
- Add a GitHub Actions workflow that builds and publishes a container image to Docker Hub / GitHub Container Registry
- Add Terraform example to provision a small cloud resource (e.g., AWS S3 or GCP Cloud Run)
- Add an Ansible playbook for configuration tasks

License

This repository currently has no license file. If you intend to make it open-source, add a LICENSE file (MIT, Apache-2.0, etc.).

Acknowledgments & resources

- DevOps course materials and instructor
- Docker documentation: https://docs.docker.com/
- GitHub Actions docs: https://docs.github.com/actions

Contact

- Author: Harsh7209
- GitHub: https://github.com/Harsh7209

---

If you'd like, I can:
- customize the README with exact details based on the files currently in the repo (I can inspect the repo and update the README to reference real files),
- add a LICENSE file, or
- create example workflows under .github/workflows to demonstrate CI.

Tell me which of these you'd like next and I'll proceed.
