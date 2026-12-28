# Development Guidelines

## Git
- Never commit directly to main.
- Create a feature branch for each task.
- Follow Conventional Commits.
- Keep commits small and logically grouped.
- Only commit and push when explicitly requested.
- Never merge pull requests without approval.

## Infrastructure
- Follow existing repository conventions.
- Manage infrastructure declaratively.
- Use GitOps for Kubernetes deployments.
- Never run terraform apply or kubectl apply
  without explicit approval.

## Security
- Never commit secrets or credentials.
- Follow least-privilege principles.
- Avoid privileged containers unless justified.
- Pin dependency versions where appropriate.

## Validation
- Run relevant linting and validation before committing.
- Update documentation where necessary.
- Explain changes and any outstanding risks.