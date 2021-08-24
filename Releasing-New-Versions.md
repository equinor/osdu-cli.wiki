WIP...

* Run tox locally to verify, lint and run tests
* Push a tag in the format _releases/v0.0.x_. This will automatically build and deploy to test.pypi.org
* Manual test in a python environment from test.pypi.org

  pip install -i https://test.pypi.org/simple/ osducli
* Manually run the release action when satisfied