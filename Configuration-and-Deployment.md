### Questions
- How to deploy model builder service (currently Compute Engine / GCP)? Describe setup steps ...
- How to configure model builder service to use specific docker images for model generators?
- How to semi-automatically build docker images after changes in generators and push them to registry? What is a proper way to schedule this via Travis CI?
- Release management for generators (exe files should come into Releases?)?
- Describe how docker machines for generators will be instantiated and configured (network bridging to acces local DB used for Celery)?
- Where are output / input files stored on Google Cloud Storage?

### Automatic Deployment to PyPI
Check https://docs.travis-ci.com/user/deployment/pypi/. There could be some issues installing travis cli, installing it via renv worked. 

Currently, TravisCI is configured (.travis.yaml) to trigger upload automatically to PyPI: https://pypi.org/manage/project/hydro-model-builder/releases/. A new build is triggered when a new release is created on GitHub: https://github.com/openearth/hydro-model-builder/releases.

Make sure to update version in setup.py before creating a new release!


