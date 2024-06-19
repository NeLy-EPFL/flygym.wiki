> [!NOTE] 
> **This page is an internal note for the developers.**

The CHECKLIST for making a new release is as follows:

- [ ] **Merge staging branch\* into main**
  - [ ] On the staging branch, UPDATE version in `setup.py`
  - [ ] On the staging branch, UPDATE `doc/source/changelog.rst`
  - [ ] IF README.md or website homepage needs to be updated, UPDATE them**
  - [ ] CREATE PR to merge staging branch into main
  - [ ] VERIFY that the CI workflows for the PR have all finished and are passing
  - [ ] VERIFY that someone else has reviewed the PR
- [ ] **Publish package to PyPI**
  - [ ] Remove existing artifacts: `rm -rf dist flygym.egg-info`
  - [ ] CREATE the wheels: `python setup.py sdist bdist_wheel`
  - [ ] PUSH the package: `python -m twine upload dist/*`
- [ ] **Publish Docker image to Docker Hub**
  - [ ] (If not done already) AUTHENTICATE to Docker Hub: `docker login`
  - [ ] BUILD the image and tag it both as the latest version (default) and explicitly using the version number: `docker build -t nelyepfl/flygym -t nelyepfl/flygym:vx.x.x .` (replace version number)
  - [ ] PUSH to Docker Hub: `docker push nelyepfl/flygym nelyepfl/flygym:vx.x.x` (replace version number)

\* The staging branch is the `dev-vx.x.x[-pre/post.x]` branch for development.

** If the overview video is updated, regenerate the GIF with `ffmpeg -i overview_video.mp4 -vf "fps=15,scale=640:-1:flags=lanczos" -c:v gif overview_video.gif`

So far I have not found it worth the time to automate this. Until it is, let's just use the checklist above.