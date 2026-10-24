> [!NOTE] 
> This is an internal note for NeuroMechFly developers.

The CHECKLIST for making a new release is as follows. COPY it to the PR for each new release.

## Release checklist

- **Prepare for merge**
  - [ ] COPY this checklist to the PR and check the boxes accordingly.
  - [ ] VERIFY that all features branches for this version are merged into a `dev-vx.x.x` branch (change version number).
  - [ ] CREATE PR titled "Version x.x.x: XXX" that merges `dev-vx.x.x` into `main`, if it doesn't exist already (change version number).
  - [ ] VERIFY that the version number in `pyproject.toml` on the `dev-vx.x.x` branch (change version number) is updated (this version number shouldn't exist on PyPI or Docker Hub yet).
  - [ ] Sync dependencies: `uv sync --all-extras`
  - [ ] VERIFY that `docs/changelog.md` on the `dev-vx.x.x` branch is updated (change version number).
  - [ ] VERIFY that `README.md` is up-to-date.
  - [ ] VERIFY that `docs/contributors.md` is up-to-date
  - [ ] VERIFY that the documentation site (`docs/`) is up-to-date.
  - [ ] VERIFY that "Open in Colab" badges in tutorial notebooks all point to the correct branch/tag (e.g., version tag). Practically, look run the following search-and-replace patterns: `@oldtag` to `@newtag`, `blob/oldtag` to `blob/newtag`.
  - [ ] EXECUTE all notebooks with `uv run bash scripts/dev/run_notebooks.sh tutorials/*.ipynb` and check the executed notebook for errors.
  - [ ] PUBLISH documentation site: `bash scripts/dev/push_doc_site.sh` (follow on-terminal instructions).
  - [ ] VERIFY that you are at the repository root level on the `dev-vx.x.x` branch (change version number).
  - [ ] RUN all tests locally: `uv run pytest`
  - [ ] VERIFY that all files are properly formatted: `uv run ruff format --check .` (and `uv run ruff format .` as needed)
  - [ ] VERIFY that all files are properly linted: `uv run ruff check .` (and `uv run ruff check --fix .` as needed). Fix remaining lint violations, or add ignore rules to `pyproject.toml`, or add `# noqa: <rule code>` to specific lines in case of one-off exceptions.
  - [ ] PUSH the dev branch: `git push origin dev-vx.x.x` (change version number).
- **Dry-run for PyPI and Docker Hub pushes**
  - [ ] ENSURE that all CI workflows pass on the latest commit on `dev-vx.x.x` (change version number).
  - [ ] REMOVE existing build artifacts: `rm -rf build/ dist/ flygym.egg-info/` (do not remove `_build` which contains `CNAME` for the docs site).
  - [ ] BUILD wheels (but don't push yet): `uv build`
  - [ ] VERIFY the wheels are successfully built and located in the `dist/` directory: `ls dist/`
  - [ ] VERIFY that the directory contains no files that should not be included in the Docker image (except those in `.dockerignore`).
  - [ ] BUILD Docker image (but don't push yet): `docker build -t nelyepfl/flygym -t nelyepfl/flygym:vx.x.x .` (change version number).
- **Make release on GitHub**
  - [ ] MERGE PR.
  - [ ] CREATE a draft release using the version number in `pyproject.toml`.
  - [ ] CREATE automatically generated release notes using the "Generate release notes" button.
  - [ ] ADD content from `CHANGELOG.md` to the release description.
  - [ ] MODIFY release note as needed (no need to include list of contributors; GitHub will do it later automatically).
  - [ ] ADD a ``## Contributors` section to the release note and add contributors' GitHub handles 
  - [ ] VERIFY if the "Pre-release" and "Latest release" checkboxes are set appropriately.
  - [ ] PUBLISH release.
- **Push to PyPI**
  - [ ] VERIFY that no edits have been made since `uv build`
  - [ ] PUSH the package: either:
    - set the `UV_PUBLISH_TOKEN` environment variable to a valid PyPI token and run `uv publish`, or
    - run `uv publish --token <token here>`. In this case, be sure to remove this line from `~/.bash_history` or `~/.zsh_history`, etc to prevent leak of the PyPI token. Alternatively, set separate environment variables in different shell init scripts and run, e.g., `uv publish --token $PYPI_TOKEN_FLYGYM`.
  - [ ] VERIFY that the new version is available at https://pypi.org/project/flygym
- **Push to Docker Hub**
  - [ ] VERIFY that no edits have been made since `docker build ...`
  - [ ] PUSH the tagged images: `docker push nelyepfl/flygym`, then `docker push nelyepfl/flygym:vx.x.x` (change version number).
  - [ ] VERIFY that the new version is available at https://hub.docker.com/r/nelyepfl/flygym
- **Clean-up and make new dev branch**:
  - [ ] UPDATE `main` branch locally: `git checkout main && git pull origin main`
  - [ ] REMOVE `dev-vx.x.x` and other now merged branches locally: `git branch -d dev-vx.x.x <other> <branches> <to> <remove>` (change version number).
  - [ ] REMOVE `dev-vx.x.x` and other now merged branches on the GitHub repo.
  - [ ] CREATE dev branch for the next release: `git checkout -b dev-vy.y.y` (change version number).
  - [ ] UPDATE version in `pyproject.toml` to `y.y.y` (change version number).
  - [ ] UPDATE locked uv file: `uv sync --extra dev --extra examples --extra warp`
  - [ ] ADD new section in `docs/changelog.md`.
  - [ ] COMMIT the changes: first verify that `git status` shows `pyproject.toml`, `uv.lock`, and `docs/changelog.md` (and nothing else) as modified-but-unstaged. Then `git add .`, `git commit -m "start new branch for vy.y.y"` (change version number).
  - [ ] PUSH new dev branch: `git push -u origin dev-vy.y.y` (change version number).
  - [ ] CREATE draft PR for the new dev branch.
  - [ ] SEND message to #neuromechfly channel on Slack.
  - [ ] UPDATE this checklist in the FlyGym wiki if you had to deviate from its current version in the release process.