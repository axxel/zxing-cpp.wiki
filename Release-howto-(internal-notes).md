## Steps to prepare a new release

1. Prepare Release page
1. Check current versions of dependencies and update (libzint, libfmt, pybind11, googletest, android)
1. Check publish-python.yml for new cibuildwheel / python version
1. Update version string in multiple places (at least 7 a.t.m.): search for old version string across all files
1. Check that publish-python, publish-winrt, publish-kn and publish-android without deployment still run
1. potentially make an RC release first

## Release
1. make the release and immediately cancel the publish-winrt GHA
1. run publish-winrt, publish-kn, publish-python, publish-android with deployment
1. `tar cvzf test_samples.tar.gz test/samples` and upload to release
1. download python/android/winrt artifacts and attach to release

## Post-Release steps
* prepare PR for [MINGW](https://github.com/msys2/MINGW-packages/pull/22971) and [Conan](https://github.com/conan-io/conan-center-index/pull/26295)
* get in touch with Debian maintainer
