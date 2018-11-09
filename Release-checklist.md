1. Make release branch from develop. Conventionally, this is called `release-x.y.z` when we’re releasing version x.y.z.

2. Inside `release-x.y.z`, update the version number in `setup.py` and update `CHANGELOG.rst`.

3. Merge `release-x.y.z` into `master` and into `develop`.

4. Tag `master` with `vx.y.z`.

5. Make a wheel and an archive with `python setup.py sdist bdist_wheel`. This will produce a `.whl` file and a `.tar.gz` file inside `dist/`.

6. Upload those files to PyPI with `twine upload path/to/wheel.whl path/to/archive.tar.gz`.

7. Create a new release on GitHub corresponding to tag `vx.y.z`. Fill in the description (this should be the same as the update in `CHANGELOG.rst`, or a summary thereof). Attaching the wheel and the archive from above.

7. Post an update on Slack, in the #releases channel.