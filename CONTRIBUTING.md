# Contributing to Headlamp's `.project`

This repository holds Headlamp's project metadata for the CNCF
[`.project`](https://github.com/cncf/automation/tree/main/utilities/dot-project)
automation. Contributions follow the [Headlamp](https://headlamp.dev) contribution
process:

- [Contributing guidelines](https://headlamp.dev/docs/latest/contributing/)
- [Code of Conduct](https://github.com/kubernetes-sigs/headlamp/blob/main/code-of-conduct.md)
- [#headlamp](https://kubernetes.slack.com/messages/headlamp) channel in the Kubernetes Slack

To contribute to Headlamp itself, open issues and pull requests in the
[headlamp](https://github.com/kubernetes-sigs/headlamp) repository instead.

## Updating the metadata

- `project.yaml` holds the project metadata, and `maintainers.yaml` holds the
  maintainer roster. Their fields are described in the
  [schema reference](https://github.com/cncf/automation/blob/main/utilities/dot-project/SCHEMA.md).
- Open a pull request with the change. The validate workflow checks both files, and
  a merge needs the approval of a maintainer listed in [CODEOWNERS](./CODEOWNERS).
- Sign off every commit (`git commit -s`). The DCO check requires a
  `Signed-off-by` line that matches the commit author.

## Security issues

Do not report security issues in public issues or pull requests. Follow the
[security issues](https://headlamp.dev/docs/latest/contributing/#security-issues)
section of the Headlamp contributing guidelines.
