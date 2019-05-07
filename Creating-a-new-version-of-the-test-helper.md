1. Merge `develop` into `master`.
1. Update the changelog.
1. Set the version using `grunt set-version --new-version=[VERSION]` (e.g., `grunt set-version --new-version=1.1.0`) & `grunt update-version`. Commit the changes.
1. Make the tag, e.g. `git tag -a 1.1.0 -m "1.1.0"`.
1. Push the tag: `git push --tags`
1. Merge `master` back to `develop`.