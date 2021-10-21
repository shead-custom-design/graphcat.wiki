* Set `graphcat.__version__` to the correct release version number "X.Y.Z" in `graphcat/__init__.py`, using semantic versioning.
* Update `docs/release-notes.rst`.
* Run `python regression.py` to ensure all tests pass.
* Run `cd docs; make clean; make html` to ensure all documentation is up-to-date.
* Update the classifiers and description in `setup.py`.
* Commit the release changes with commit message `Graphcat version X.Y.Z`.
* Push the release commit.
* Tag the release commit with `git tag -a vX.Y.Z -m "Graphcat version X.Y.Z"`
* Push the release tag with `git push origin vX.Y.Z`
* Add release notes in github.
* Build the new source release: `python setup.py sdist`
* Upload the source release to PyPi: `python -m twine upload --repository pypi dist/graphcat-X.Y.Z.tar.gz`
* Bump `graphcat.__version__` to a new development version number "X.Y.Z-dev".
* Remove any features that were deprecated in the new release.
* Post details to https://github.com/shead-custom-design/graphcat/discussions.