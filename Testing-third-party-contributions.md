The Guardian's internal CI and build system will not trigger for PRs from third parties to prevent security issues. If you have reviewed a PR and want to create a build to test in our integration environment then you can do the following:

```
PR=<number-of-pr>
git fetch origin pull/${PR}/merge:pr${PR}
git push origin pr${PR}:pr${PR}
```

This will create a new remote ref for the PR in question. It won't automatically update so you'll need to repeat this if the PR is updated.