1. Ensure that the documentation has kept up with the features being released.

2. Make release branch from develop. Conventionally, this is called `release-x.y.z` when we’re releasing version x.y.z.

3. Inside `release-x.y.z`, update the version number in `setup.py` and update `CHANGELOG.rst`.

4. Merge `release-x.y.z` into `master` and into `develop`.

5. Tag `master` with `vx.y.z`.

6. Make a wheel and an archive with `python setup.py sdist bdist_wheel`. This will produce a `.whl` file and a `.tar.gz` file inside `dist/`.

7. Upload those files to PyPI with `twine upload path/to/wheel.whl path/to/archive.tar.gz`.

8. Check that the correct version is now PyPI by running `pip install anonlink==x.y.z` in a new virtualenv.

9. Create a new release on GitHub corresponding to tag `vx.y.z`. Fill in the description (this should be the same as the update in `CHANGELOG.rst`, or a summary thereof). Attaching the wheel and the archive from above.

10. Post an update on Slack, in the #releases channel.