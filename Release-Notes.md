## v1.2.0

* Separated `publishGhPages` task into:
  * `prepareGhPages`: clones remote and copies in new files
  * `publishGhPages`: pushes the changes
* Added experimental `org.ajoberstar.grgit` plugin the adds a `grgit` object to the project opened based on the project directory.
* Uses grgit 1.3.0.

## v1.1.0

* Bug fix: Update `org.ajoberstar.release-opinion` to use `grgit.resolve.toCommit(String)` instead of the removed `grgit.resolveCommit(String)`.
* Make deletion of gh-pages content optional. (Thanks to [Stu Arnett](https://github.com/twincitiesguy))
* Added a new pre-release strategy for alpha, beta, and rc as an alternative to the default milestone, rc. (Thanks to [Henry Addo](https://github.com/eyedol))
* Update to grgit 1.1.0.

## v1.0.0

* Better multi-project support for [release plugins](release plugins 1.x):
  * The release plugins now apply the inferred version to all projects in the build.
  * Project name is included in logging during version inference. (Thanks to [Aaron Zirbes](https://github.com/aaronzirbes))
* Using [Grgit](https://github.com/ajoberstar/grgit) 1.0.0.

## v0.13.0

* New [RebuildVersionStrategy](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/release/semver/RebuildVersionStrategy.html) added to fix #84. Can be used to reuse the latest version tagged at `HEAD`, as long as the repo is clean and no `release.` properties are set on the Gradle project.
* The rebuild strategy is added to the `org.ajobestar.release-opinion` plugin.

## v0.12.0

* Added support for Gitflow branches in [Strategies](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/release/opinion/Strategies.Normal.html). Thanks to [Rob Spieldenner](https://github.com/rspieldenner).

## v0.11.2

* Fixed #77 by ensuring that the `org.ajoberstar.release-opinion` plugin correctly handles the first
release, where no previous tag exists.

## v0.11.1

* Added a `prepare` task to the `BaseReleasePlugin`, which will verify that the current branch is not behind its tracked counterpart.
* No longer running a `fetch` everytime the version is inferred (just during the `prepare` task).
* **Possible breaking change:** Removed the `allowBranchBehind` flag on `SemVerStrategy` since the fetch doesn't happen until after version inference.

## v0.11.0

* **Breaking Change:** `org.ajoberstar.grgit-release` replaced by `org.ajoberstar.release-base` and `org.ajoberstar.release-opinion`. The goal was to provide far more flexibility for script authors to match up with their release processes.

See the updated docs starting from [here](https://github.com/ajoberstar/gradle-git/wiki/Release%20Plugins).

### v0.10.1

* Fix #70 by ensuring the the version is inferred during the `prepare` task.

## v0.10.0

* Primary goal of this release is to get the plugin into the new [Gradle plugin portal](http://plugins.gradle.org).
  * **Breaking change:** Plugin ID's changed from `github-pages` to `org.ajoberstar.github-pages` and `grgit-release` to `org.ajoberstar.grgit-release`.
  * **Possibly breaking change:** Built against Gradle 2.1. This may break compatibility with earlier Gradle versions.
* **Possibly breaking change:** `github-pages` will now do a full sync of the content. If you were relying on it leaving some of the files
outside of your `githubPages.pages` definition alone, this will cause problems for you.
* Allow custom logic for determining if a version is releasable. (#59, courtesy of [Benjamin Muschko](https://github.com/bmuschko))
* No longer throwing `IllegalStateException` when getters on `InferredVersion` are used before the version is inferred.

NOTE: I'm planning on completely rewriting the `grgit-release` plugin for the next release in order to provide more flexibility for
people with other needs.

## v0.9.0

* Breaking change for the `grgit-release` plugin.
  * The `ready<Scope>As<Stage>` and `release<Scope>As<Stage>` tasks were replaced
by a `prepare` and a `release` task.
  * Scope and stage are now provided by project properties `release.scope` and
`release.stage`.
  * Version inference happens when `toString` is called, instead of when the task
graph is ready.
  * These changes work around some eager evaluation of the version experienced
with the `maven-publish` and some other plugins.

## v0.8.0

* Updated `GithubPagesPluginExtension` to allow configuration of commit message
used.
* Added an opinionated release plugin `grgit-release`. See docs above for info.

## v0.7.1

* Fixed `publishGhPages` to actually work. (Sorry about that...)

## v0.7.0

* Complete rewrite of the Git layer in the [grgit](https://github.com/ajoberstar/grgit) library.
* Git functionality can be used in a more free form manner, rather than dedicated tasks for each operation.
* Breaking Changes:
  * The API has almost completely changed. See the Groovydoc of [gradle-git](http://ajoberstar.org/gradle-git/docs/groovydoc/) and [grgit](http://ajoberstar.org/grgit/docs/groovydoc/index.html) for details.
  * Plugin requires Java 7. Comment on [issue 42](https://github.com/ajoberstar/gradle-git/issues/42) if you have any feedback on that.

## v0.6.5

* Fixing `GitPush.namesOrSpecs(String...)` to avoid NPE.

## v0.6.4

* Adding `targetPath` property to `github-pages` plugin to allow pushing to branches besides `gh-pages`. Contributed by [Alexander Heusingfeld](https://github.com/aheusingfeld)
* Fix to bypass SSHAgentConnector in certain situations where correct libraries aren't in place.

## v0.6.3

* Fixed jsch-agent-proxy support to fall back to other options when agents aren't really available. See #31.

## v0.6.2

* Added `GitInit` to simply initialize a new local Git repo. Contributed by [Rasmus Praestholm](https://github.com/Cervator)

## v0.6.1

* Updated `GitPush` to support specifying branch names or specs to push. Contributed by [Benjamin Muschko](https://github.com/bmuschko)

## v0.6.0

* Added support for jsch-agent-proxy. This allows use of sshagent and Pageant to provide ssh credentials.

## v0.5.0

* Added support for checking out tags on `GitClone`.
* Fixed a bug with `GitAdd` that prevented  adding individual files from a subdirectory of the repository.

## v0.4.0

* Minor update to `GitCommit` to allow include/exclude rules for the files to commit, courtesy of [Evgeny Shepelyuk](https://github.com/eshepelyuk).

## v0.3.0

* Added `GitBranchCreate`, `GitBranchList`, `GitBranchTrackingStatus`, `GitCheckout`, `GitStatus`
tasks courtesy of [Evgeny Shepelyuk](https://github.com/eshepelyuk).

## v0.2.3

* Added `GitClean` and `GitLog` tasks contributed by [Alex Lixandru](https://github.com/alixandru)

NOTE: The `GitLog` tag only supports commit hashes (abbreviated or full).  Tag names do not work
right now.

## v0.2.2

* Fix: If `cloneGhPages` does not checkout the `gh-pages` branch, most likely because it doesn't
exist, the task will fail.

## v0.2.1

* Added `GitFetch`, `GitMerge`, `GitPull`, and `GitReset` tasks contributed
by [Alex Lixandru](https://github.com/alixandru).

## v0.2.0

This release does contain breaking changes.

* Consolidated plugins into `GithubPagesPlugin`.  The existing `GithubPlugin`
and `GitPlugin` provided no useful functionality.
* Centralized implementation for retrieving authentication.

## v0.1.2

* Added support for SSH connections with the help of [Urs](https://github.com/UrsKR)

## v0.1.1

* Added `GitTag` task contributed by [Urs Reupke](https://github.com/UrsKR).
* The `repoPath` for all Git tasks is defaulted to the root project's directory.

## v0.1.0

Initial release.
