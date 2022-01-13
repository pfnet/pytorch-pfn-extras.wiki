- Create a version bump pull-request and merge (e.g., https://github.com/pfnet/pytorch-pfn-extras/pull/24)
- Make sure that [all closed pull-requests](https://github.com/pfnet/pytorch-pfn-extras/pulls?q=is%3Apr+is%3Aclosed+no%3Amilestone) have a milestone
    - Set "Closed PRs" milestone to closed (unmerged) pull-requests
- Create a release note draft on GitHub and review it
- Publish the release note (git tag is created)
- Build a sdist and upload it to the PyPI repositories

```
# Update packaging tools (MANDATORY!)
pip install -U pip twine setuptools

# Create a sdist
python setup.py sdist

# Upload to PyPI
twine upload dist/pytorch-pfn-extras-*.tar.gz

# Upload to internal PyPI (REPLACE `pypi.example.com` WITH THE INTERNAL PYPI REPOSITORY URL)
twine upload --repository-url https://pypi.example.com/simple dist/pytorch-pfn-extras-*.tar.gz
```

- Create a milestone for the next release
- Move open pull-requests from the current milestone the next one
- Close the current milestone
- Make an announcement