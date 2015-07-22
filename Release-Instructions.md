# Steps necessary to release new version
1. Update version number in `functional/__init__.py`
2. Update version number in `setup.py`
3. Run `nosetests`
4. Run `python3 -m unittest`
5. Run `python setup.py sdist bdist_wheel`
6. Commit and push release `git add .; git commit -m "Release X.X.X"; git push origin master`
7. Tag release `git tag -a vX.X.X` and push `git push --tags`
8. Remove old releases from directory
9. Release to pypi: `twine upload dist/*` (username: prodriguez), insure new version shows up
10. Insure correct default version is selected
11. Create release notes on github