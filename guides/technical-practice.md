# DevOps interview practice guide

This is an original practice checklist, not a record of questions asked by any company. Use it alongside the interview write-ups in this repository.

| Topic | Hands-on exercise | Evidence to explain |
| --- | --- | --- |
| Git | Create a branch, commit a change and review a diff | Branch history and pull request |
| Terraform | Run `terraform fmt -check`, `terraform init -backend=false` and `terraform validate` in a disposable example | Formatting and validation results |
| Docker | Run an nginx container bound to localhost | HTTP response and container logs |
| Kubernetes | Inspect a failing pod in a local cluster | Events, logs and readiness status |
| CI/CD | Design separate validation and deployment stages | Approval gates and least-privilege credentials |

## Local Docker exercise

```sh
docker run --rm -d --name interview-nginx -p 127.0.0.1:8080:80 nginx:alpine
curl -f http://127.0.0.1:8080/
docker logs interview-nginx
docker stop interview-nginx
```

## Troubleshooting answer structure

1. Clarify impact and recent changes.
2. Gather logs, metrics and configuration evidence.
3. Form a hypothesis and test it with the least disruptive action.
4. Verify recovery and explain preventive measures.

Use disposable local environments. Do not apply Terraform to a shared cloud subscription or disclose credentials during practice.
