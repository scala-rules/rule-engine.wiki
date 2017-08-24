# Release Steps

If you have privileges to release Scala Rules, but have yet to setup your workspace to perform releases, check out the resources at [[Setting up your workspace]].

**Note**: Directly pushing to master is not allowed, so release tasks are performed on a branch.

**Note 2**: These steps assume you have a fully successful build before you even _think_ about releasing. If you release a broken build.... I _will_ find you. ;) (If you're unsure, run `sbt verify` first)

1. Create and checkout a new release branch: `git checkout -b release/v<version>`
2. Edit `build.sbt` and set the `version` variable to the correct version (without `SNAPSHOT`)
3. Commit `build.sbt` with message `Releasing <version>`
4. Run `sbt release` and wait ...
5. Login to Nexus at `oss.sonatype.org`
6. Find the staging repository
  1. Select it and click 'Close'
  2. If all goes well and 'Close' has completed, click 'Release'
7. Tag the release commit with `git tag v<version>`
8. Edit `build.sbt` and set the `version` variable to the next development version (**with** `SNAPSHOT`)
9. Commit `build.sbt` with message `Bumping to development`
10. Push the branch to GitHub
11. Push the new tag to GitHub `git push --tags`
12. Merge the branch to `master`

*Note:* It can take up to two hours for the newly released artefact to appear in Maven Central.