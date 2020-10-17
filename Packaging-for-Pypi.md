Refer to [https://packaging.python.org/tutorials/packaging-projects/](https://packaging.python.org/tutorials/packaging-projects/)

**Copy source code directory to a new work folder for packaging**

`python3 -m pip install --user --upgrade setuptools wheel`

`python3 setup.py sdist bdist_wheel`

`python3 -m pip install --user --upgrade twine`

`python3 -m twine upload dist/*`

