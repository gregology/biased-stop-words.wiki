Update version in setup.py
```
workon biased_stop_words
git submodule foreach git pull origin master
python setup.py sdist
twine upload dist/* # Or specific version
```