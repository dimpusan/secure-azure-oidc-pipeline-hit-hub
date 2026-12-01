# Secure Azure OIDC Pipeline

A Python Flask app deployed to Azure with GitHub Actions, using OIDC (no secrets stored in GitHub).

## Structure
- application/ : Flask app, requirements.txt, Dockerfile
- terraform/ : Azure infrastructure code
- .github/workflows/ : dev and prod deployment pipelines
