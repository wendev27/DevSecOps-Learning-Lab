# DevSecOps Learning Lab

A hands-on lab where I learn DevOps and DevSecOps by building. Each topic is a
checkpoint: understand it, implement it, test it, document it, then apply it
to a real project ([SmartFlood](https://github.com/wendev27/SmartFlood)).

Solo project, Jun 2026 to present, built through pull requests with verified commits.

## What this repo demonstrates

- **CI/CD:** GitHub Actions running Node tests, building Docker images, publishing to Docker Hub
- **Pipeline security:** CodeQL static analysis and Trivy container scanning in CI
- **Branch protection:** rules on `main`, with the gate tested against a failing PR ([#27](https://github.com/wendev27/DevSecOps-Learning-Lab/pull/27))
- **Secure coding practice:** SQL injection fix and rate limiting on a deliberately vulnerable lab app ([#29](https://github.com/wendev27/DevSecOps-Learning-Lab/pull/29))
- **Infrastructure basics:** Docker Compose, Nginx reverse proxy with HTTPS, PostgreSQL, Redis, Prometheus/Grafana, Kubernetes on Kind

## Currently working on

AWS fundamentals, then Terraform. Full plan: [docs/ROADMAP.md](docs/ROADMAP.md)

## Repository map

| Folder                              | Contents                                             |
| ----------------------------------- | ---------------------------------------------------- |
| `04-docker/` – `05-docker-compose/` | Containers, images, volumes, networking, Compose     |
| `06-github-actions/` – `07-ci-cd/`  | Workflows and deployment pipelines                   |
| `08-security/`                      | CodeQL, Trivy, OWASP practice                        |
| `09-nginx/` – `12-monitoring/`      | Reverse proxy, PostgreSQL, Redis, Prometheus/Grafana |
| `13-kubernetes/`                    | Kind cluster, Pods, Deployments, Services            |
| `docs/`                             | Roadmap, notes, checkpoint write-ups                 |

## How each checkpoint works

Understood, implemented, tested, documented, reflected on. Notes live next to the code.
