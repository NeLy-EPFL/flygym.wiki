> [!NOTE]
> This is an internal note for NeuroMechFly developers.

The CHECKLIST for making a new release is as follows. `scripts/dev/start_next_dev.sh` and `scripts/dev/prepare_release.sh` post it as a comment on the release PR automatically, so keep everything after the "Release checklist" heading suitable for a PR comment.

## One-time setup

These only need to be done once per repository:

- PyPI: on the flygym project's publishing settings, add a trusted publisher with owner `NeLy-EPFL`, repository `flygym`, workflow `release.yml`, and environment `pypi`. No PyPI token is needed afterwards.
- GitHub: add the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (a Docker Hub access token with write access to `nelyepfl/flygym`).
- Optional: in the repository settings, add required reviewers to the `pypi` environment so that the PyPI upload waits for manual approval.

Locally, you need `uv` and the GitHub CLI (`gh`), logged in (`gh auth login`) with an account that has write access to the repository. The scripts check this before doing anything. Docker is no longer needed locally.

## Release checklist

- **Prepare for merge**
  - [ ] COPY this checklist as a reply to the PR
  - [ ] VERIFY that all feature branches for this version are merged into the `dev-vx.x.x` branch (change version number).
  - [ ] VERIFY that `docs/changelog.md` on the `dev-vx.x.x` branch is updated, including the `### Contributors` section. This section becomes the top of the GitHub release notes.
  - [ ] VERIFY that `README.md` is up-to-date.
  - [ ] VERIFY that `docs/contributors.md` is up-to-date.
  - [ ] VERIFY that the documentation site (`docs/`) is up-to-date.
  - [ ] RUN `bash scripts/dev/prepare_release.sh x.x.x` on the `dev-vx.x.x` branch (change version number). It is safe to rerun, e.g. after editing the changelog. The script:
    - checks that `gh` is installed, logged in, and has write access to the repository,
    - sets the version in `pyproject.toml` and syncs dependencies (`uv sync --all-extras`),
    - points the "Open in Colab" badges and `pip install` lines in `tutorials/` to the `vx.x.x` tag, and lists the notebooks it changed,
    - checks formatting and linting with ruff, that the version is not on PyPI yet, and that the changelog has a section for it,
    - optionally executes all tutorial notebooks and runs all tests locally, including the GPU tests that CI skips (answer `y` unless you have just done so),
    - asks for confirmation, then commits the changes,
    - asks for confirmation, then pushes the branch,
    - copies this checklist as a reply to the PR from `dev-vx.x.x` into `main` (creating it if it doesn't exist), and marks the PR as ready for review.
  - [ ] VERIFY that the executed notebooks contain no errors.
  - [ ] PUBLISH documentation site: `bash scripts/dev/push_doc_site.sh x.x.x` (change version number; follow on-terminal instructions).
  - [ ] ENSURE that all CI workflows pass on the PR. The "Release" workflow runs the release readiness checks (ruff, version, changelog, tutorial links) and dry-run builds of the wheel and the Docker image. It skips draft PRs, so it only runs once the PR is ready for review.
- **Make release on GitHub**
  - [ ] MERGE PR.
  - [ ] RUN `bash scripts/dev/draft_release.sh x.x.x` (change version number). It checks that `main` has version `x.x.x` and a changelog section for it, then creates (after asking) or updates a draft GitHub release targeting `main`, with the changelog section followed by GitHub's generated release notes. GitHub creates the `vx.x.x` tag on `main` when the release is published.
  - [ ] EDIT the draft release notes as needed. In particular, convert MkDocs admonitions (`!!! danger "..."`) to GitHub alerts (`> [!CAUTION]`). If the changelog changed after the last run of `draft_release.sh`, rerun it (this overwrites the notes) or edit the notes by hand.
  - [ ] VERIFY that the "Set as a pre-release" and "Set as the latest release" checkboxes are set appropriately. The script sets "pre-release" for a/b/rc versions. "Latest release" also decides whether the Docker image is tagged `latest`; uncheck it e.g. for a patch release of an older version line.
  - [ ] PUBLISH release. This triggers the "Release" workflow, which checks that the tag matches the package version, builds the wheel and the Docker image from the tag, pushes the image to Docker Hub (`vx.x.x`, plus `latest` if this is now the latest release), and finally uploads the wheel to PyPI.
  - [ ] VERIFY that the "Release" workflow succeeded and that the new version is available at https://pypi.org/project/flygym and https://hub.docker.com/r/nelyepfl/flygym.
- **Clean-up and make new dev branch**
  - [ ] REMOVE `dev-vx.x.x` and other now merged branches locally (`git branch -d dev-vx.x.x <other> <branches> <to> <remove>`) and on the GitHub repo (change version number).
  - [ ] RUN `bash scripts/dev/start_next_dev.sh y.y.y` (change version number). The script:
    - checks that `gh` is installed, logged in, and has write access to the repository,
    - updates `main` from `origin` and checks that the `vx.x.x` tag exists,
    - creates the `dev-vy.y.y` branch, sets the version in `pyproject.toml`, and syncs dependencies (`uv sync --extra dev --extra examples --extra warp`),
    - adds a new section to `docs/changelog.md`,
    - checks that only `pyproject.toml`, `uv.lock`, and `docs/changelog.md` changed, then commits,
    - asks for confirmation, then pushes the branch and opens a draft PR from `dev-vy.y.y` into `main` with this checklist as a comment.
  - [ ] SEND message to #neuromechfly channel on Slack.
  - [ ] UPDATE this checklist in the FlyGym wiki if you had to deviate from its current version in the release process.