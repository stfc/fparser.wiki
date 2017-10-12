# Reviewing guidelines

1. Check that branch is up-to-date with master (the pull request should report that the branch can be "merged automatically"). If not, return to developer for them to bring it up-to-date.
2. Check all tests pass (done automatically by travis)
3. Use the "Files changed" tab on the pull request to review all code changes. Check that all code modifications are as pythonic as possible, easy to understand and that the code is correct. Comments and requests for changes may be made in-line on the "Files changed" tab. This makes it easier for the developer to see which part of the code is being discussed.
4. Check that the interface to any new/modified routine/method is fully documented using Sphinx markup (see [[InterfaceMarkup]]).
5. Check all modified/new code is covered (coveralls runs automatically but you still need to check)
6. Check all modified/new code conforms to pep8 (landscape runs automatically but you still need to check)
7. Check all modified/new code conforms to pylint
8. Check that any x-failing tests are unaffected by the current issue
9. Check documentation builds correctly
10. Check documentation is up-to-date if new functionality has been added in the issue

Note, we will require all tests to pass or xfail, for all new changes to be covered and all changes to conform to pep8 and pylint. However, in the short term we need to fix some failing tests and learn how to integrate pep8 and pylint testing.

# Merging a branch to master

Once a pull-request has passed code review, the code reviewer should merge the associated branch onto master:

1. Check-out the most recent version of the branch
2. Check that all tests pass in this version (sanity check)
3. Check that the documentation builds in this version (sanity check)
4. Update the changelog in the top-level directory (using the text describing the Issue)
5. Commit these changes and push branch to github
6. On the pull-request page on github, request the branch be merged to master
7. Checkout the latest master branch and check that all tests still pass
8. Delete the original branch
9. Close the associated issue
