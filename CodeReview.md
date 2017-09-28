# Reviewing guidelines

1. Check all tests pass (done automatically by travis)
2. Check all modified/new code is covered (coveralls runs automatically but you still need to check)
3. Check all modified/new code conforms to pep8 (landscape runs automatically but you still need to check)
4. Check all modified/new code conforms to pylint
5. Check that any x-failing tests are unaffected by the current issue
6. Check documentation builds correctly
7. Check documentation is up-to-date if new functionality has been added in the issue
8. Check that the examples work. Consider whether the ticket includes significant new functionality that would benefit from being demonstrated in an example (and if so, whether it is). 

Note, we will require all tests to pass or xfail, for all new changes to be covered and all changes to conform to pep8 and pylint. However, in the short term we need to fix some failing tests and learn how to integrate pep8 and pylint testing.