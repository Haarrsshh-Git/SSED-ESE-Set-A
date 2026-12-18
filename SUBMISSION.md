# Submission details (fill before creating PR)

- **Name:** <YOUR NAME>
- **University Roll No:** <YOUR ROLL NO>
- **GitHub repo (fork):** <YOUR FORK URL>
- **Docker Hub images:**
  - Backend: <docker.io/USERNAME/bookstore-backend:1.0.0>
  - Frontend: <docker.io/USERNAME/bookstore-frontend:1.0.0>

## Deployment details
- Cluster: Minikube / Kind / Other: <...>
- Namespace: `bookstore`
- Frontend URL: <http://bookstore.local or http://localhost:8080 via port-forward>
- Backend health: <URL>/health
- Metrics endpoint: <URL>/metrics

## Q1 Checklist
- [ ] Frontend & backend Dockerfiles created/optimized
- [ ] Images built, tagged, pushed
- [ ] Namespace/Deployments/Services created
- [ ] ConfigMap + Secret used
- [ ] PVC mounted for PostgreSQL
- [ ] Resource requests/limits set (frontend+backend)
- [ ] Liveness/readiness probes on backend `/health`
- [ ] Frontend loads catalogue and demo order works

## Q2 Checklist
- [ ] `/metrics` verified
- [ ] Prometheus scraping backend target UP
- [ ] 3 PromQL queries executed
- [ ] Grafana dashboard "Online Bookstore Monitoring" with 4 panels
- [ ] Alert rule: 5xx > 5% for 2 minutes (with min-traffic/no-data handling)
- [ ] Screenshots + dashboard JSON + configs included

## Notes
- Any deviations or extra steps:
  - <...>