# Reviewing guidelines

1. Check that branch is up-to-date with master (the pull request should report that the branch can be "merged automatically"). If not, return to developer for them to bring it up-to-date.
2. Check all tests pass (done automatically by travis)
3. Use the "Files changed" tab on the pull request to review all code changes. Check that all code modifications are as pythonic as possible, easy to understand and that the code is correct. Comments and requests for changes may be made in-line on the "Files changed" tab. This makes it easier for the developer to see which part of the code is being discussed.
4. Check all modified/new code is covered (coveralls runs automatically but you still need to check)
5. Check all modified/new code conforms to pep8 (landscape runs automatically but you still need to check)
6. Check all modified/new code conforms to pylint
7. Check that any x-failing tests are unaffected by the current issue
8. Check documentation builds correctly
9. Check documentation is up-to-date if new functionality has been added in the issue

Note, we will require all tests to pass or xfail, for all new changes to be covered and all changes to conform to pep8 and pylint. However, in the short term we need to fix some failing tests and learn how to integrate pep8 and pylint testing.