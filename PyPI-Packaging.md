# PyPI Packaging

## Setting up PyPI tokens:

Log in to both https://test.pypi.org/ and https://pypi.org/

Generate API tokens for each.

Create ~/.pypirc and place into it the following (pasting in the tokens from the step above):

```
[pypi]
username = __token__
password = pypi-AgEIcH...

[testpypi]
username = __token__
password = pypi-AgENdG...
```

## Uploading to PyPI:

1. Ensure the package version is bumped up as appropriate and that the tag and release have been created
1. Build: `python setup.py sdist bdist_wheel` (you may need to pip install wheel first)
1. Test the build: `python3 -m twine check dist/*`
1. Upload to PyPI Test: `python3 -m twine upload --repository testpypi dist/*`
1. Check the package at the URL supplied
1. Upload to PyPI: `python3 -m twine upload dist/*`