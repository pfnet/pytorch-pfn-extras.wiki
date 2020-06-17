- Create a version bump pull-request and merge (https://github.com/pfnet/pytorch-pfn-extras/pull/24)
- Create a release (tag) on GitHub
- Build a sdist
- Upload sdist to PyPI

```
python setup.py sdist
twine upload dist/pytorch-pfn-extras-*.tar.gz
```
- Create a milestone for the next release
- Move open pull-requests from the current milestone the next one
- Close the current milestone
- Make an announcement at @ChainerOfficial