# Release Process
- main is production-ready, every release is tagged (v1.0.0).
- Every change goes through a feature branch and a pull request.
- Copado CI jobs deploy: Dev org > Git > UAT org.
- Rollback: redeploy the previous commit or tag.
