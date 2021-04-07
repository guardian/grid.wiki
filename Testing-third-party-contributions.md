The Guardian's internal CI and build system will not trigger for PRs from third parties to prevent security issues. If you have reviewed a PR and want to create a build to test in our integration environment then you can do the following:

```
./dev/script/push-pr.sh $PR
```

This creates a new branch as if the PR changes had beeen merged into master and pushes it back up with a new name that will be picked up by CI and CD. 

*Note:* It won't automatically update so you'll need to repeat this if the PR is updated.