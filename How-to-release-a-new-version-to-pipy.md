# How to release a new version of defcon-monitoring to pipy

- [How to release a new version of defcon-monitoring to pipy](#how-to-release-a-new-version-of-defcon-monitoring-to-pipy)
  - [1 Fork the repo](#1-fork-the-repo)
  - [2 Change number verion in setup.py](#2-change-number-verion-in-setuppy)
  - [3 Create a tag](#3-create-a-tag)
  - [4 push fork](#4-push-fork)
  - [5 push tag](#5-push-tag)
  - [6 pull request](#6-pull-request)
  - [7 push on pypi](#7-push-on-pypi)

## 1 Fork the repo

https://help.github.com/en/articles/fork-a-repo

## 2 Change number verion in setup.py
```
setup(
   name='defcon-monitoring',
   version='0.2.0',
```

## 3 Create a tag
`git tag -a v0.2.0`

## 4 push fork
`git push HEAD:master`

## 5 push tag
`git push HEAD:master --tags`

## 6 pull request
https://help.github.com/en/articles/creating-a-pull-request

## 7 push on pypi
defcon in pipy is: __defcon-monitoring__

```
pip install -e .
pip install twine
pip install m2r (specifik to defcon)
python setup.py sdist
twine upload dist/defcon-monitoring-0.2.0.tar.gz --verbose
```

Made by @jbjouvin