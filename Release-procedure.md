This page lists the steps for doing a release. In principle, we follow the principles of [semantic versioning](http://semver.org/), though some "features" might slip into `x.y.Z` releases.

### Pre release

* write release notes
* check docs in `__init__.py`, `index.rst` and `README.md`
* test all examples on Chrome / Firefox / Edge

### Release

* bump `__version__`
* `git tag vx.y.z`
* `git push vx.y.z`
* trigger build on conda-forge
* `python setup.py register`
* `python setup.py sdist bdist_wheel --universal upload`

### After release

* bump `__version__` to `x.y.z-dev`
* spread the word
