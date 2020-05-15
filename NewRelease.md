# Guidelines for a new fparser release

 1. Create a "new api x.y.z" issue.
 2. Make sure you have the latest version of the master branch (clone or checkout master and pull).
 3. Ensure master is frozen.
 4. Update the version number in the documentation (`conf.py`). Commit
 5. Update the changelog file (`CHANGELOG.md`). Commit.
 6. Update the 'News' section of the README.md. Commit.
 7. Update the version number in `setup.py`. Commit
 8. Push changes to origin (`git push`)
 9. Create a new tagged copy using (`git tag -a x.y.z`) where x.y.z is the new version number
 10. Push new tag to origin (`git push --tags`)
 11. Check GitHub has created a new release.
 12. Check read-the-docs documentation has updated.
 13. Check the new pypi release has been created (`sudo pip install fparser --update`)
 14. Close issue

## Manually uploading a release to pypi

In theory, pushing a tag to GitHub should automatically trigger Travis to publish a new
release on pypi. In the event that this fails then this is what must be done...

Make sure you have the latest versions of the necessary packages:

    pip install --upgrade setuptools wheel twine

Build the distribution:

    cd fparser/
    python3 setup.py sdist bdist_wheel

Upload the version you've just built (replace the "0.0.11" below as appropriate). This will prompt for your PyPi credentials:

    twine upload dist/fparser-0.0.11*

