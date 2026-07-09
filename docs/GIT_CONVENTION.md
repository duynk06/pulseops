
# Git Convention

## Branch Strategy

The project uses a simple Git workflow.

```txt
main        stable production-ready code
dev         integration branch
feature/*   new features
fix/*       bug fixes
docs/*      documentation updates
chore/*     tooling and configuration
Branch Naming
feature/auth
feature/api-check-management
feature/monitoring-worker
feature/status-page

fix/login-validation
fix/api-check-timeout

docs/update-readme
chore/add-docker-compose
Commit Message Convention

Use clear and meaningful commit messages.

feat: add user register api
feat: create api check form
fix: handle invalid jwt token
docs: update project roadmap
chore: add docker compose
refactor: split auth service
Commit Types
Type	Meaning
feat	New feature
fix	Bug fix
docs	Documentation
style	Code style only
refactor	Code refactor
test	Add or update tests
chore	Config, tooling, build
Pull Request Rule

Every feature should be developed in a separate branch.

git checkout dev
git pull origin dev
git checkout -b feature/auth

After finishing:

git add .
git commit -m "feat: add authentication module"
git push origin feature/auth

Then create a pull request into dev.

Main Rules
Do not commit directly to main.
Do not push .env.
Do not commit generated files.
One branch should focus on one feature.
One commit should describe one meaningful change.
Always update documentation when behavior changes.