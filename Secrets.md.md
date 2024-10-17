# Secrets Scanning Tools
Use these tools to identify and manage sensitive information across codebases and repositories.

## 2ms
- **Description**: Detects and protects secrets across files, including CMS, chat systems, and Git repositories.
- **Usage**:
  ```bash
  # Scan a local repo
  2ms git .
  ```
- [GitHub](https://github.com/Checkmarx/2ms)

## gitleaks
- **Description**: Scans Git repositories for secrets like API keys and tokens.
- **Usage**:
  ```bash
  gitleaks detect --source=<path_to_repo>
  ```
- [GitHub](https://github.com/gitleaks/gitleaks)

## git-secrets
- **Description**: Prevents committing secrets to Git repositories by scanning commits for patterns.
- **Usage**:
  ```bash
  git secrets --install
  ```
- [GitHub](https://github.com/awslabs/git-secrets)

## trufflehog
- **Description**: Finds secrets in repositories and cloud storage using entropy and pattern matching.
- **Usage**:
  ```bash
  trufflehog --no-update git https://github.com/example/repo
  ```
- [GitHub](https://github.com/trufflesecurity/trufflehog)