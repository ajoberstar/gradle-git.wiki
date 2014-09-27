Added in 0.8.0, Removed in 0.11.0

### Other Options for Gradle Release Plugins

Before describing this plugins functionality I want to point out the other plugins available (that I'm aware of):

* [townsfolk/gradle-release](https://github.com/townsfolk/gradle-release) - designed to work like the Maven Release
plugin. If that's what you're looking for this is your best option.
* [ari/gradle-release-plugin](https://github.com/ari/gradle-release-plugin/) - Seems purely oriented around versioning
the release and tagging it. Versions are generated dynamically based on current branch or tag.
* [stianh/gradle-release-plugin](https://github.com/stianh/gradle-release-plugin) - Similar approach (and created before)
the `ari` plugin. However, as of `4/13/14` it hasn't had any commits in 9 months.

### Approach of org.ajoberstar.grgit-release

The `org.ajoberstar.grgit-release` plugin is intended to be opinionated, and I am not trying to meet all needs. The core principles of
this plugin are:

* [Semantic versioning](http://semver.org) is the ideal way to version code (for most use cases).
* A Git repository contains enough information to be able to build useful version numbers that comply with semver, with
limited direction from the user. **The version should not need to be hardcoded into the source code.**

The general functionality involves:

1. Inferring the desired version based on the nearest tagged version(s) (similar to `git describe`) and the users input
of the **scope** of the changes being made and what **stage** of development they are in.
1. Ensuring all changes in the repository have been committed.
1. Ensuring there aren't any commits in the upstream branch that haven't been merged yet.
1. Validating that there have been commits since the nearest version. (Don't re-release with a different version.)
1. Optionally, checking all Java/Groovy files for @since tags. If they exist, ensure that they match a version that has
been tagged in the repository or the version that was just inferred.
1. Execute whatever release tasks the user specified in the plugin configuration. (e.g. `build`, `publishToRepo`)
1. Optionally, tag the release. Can be configured to only tag certain types of versions. (e.g. only `final` and `rc`)
1. Push changes in current branch to the remote. If a tag was made it will also be pushed.

### Applying the Plugin

Only the `grgit` property is mandatory. `releaseTasks` should be filled in if
you want the code built or published. Everything else has defaults, as noted
below.

```groovy
apply plugin: 'org.ajoberstar.grgit-release'

import org.ajoberstar.grgit.*

release {
  grgit = Grgit.open(project.file('.'))
  remote = 'upstream' // default is 'origin'
  prefixTagNameWithV = false // default is true
  releaseTasks = ['build', 'publishGhPages', 'bintrayUpload'] // defaults to []
  enforceSinceTags = true // default is false

  version {
    untaggedStages = ['alpha'] // default is ['dev']
    taggedStages = ['beta'] // default is ['milestone', 'rc']
    useBuildMetadataForStage = { true } // default is { stage -> stage != 'final' }
    createBuildMetadata = { new Date().format('yyyy.MM.dd.hh.mm.ss') } // default is { grgit.head().abbreviatedId }
  }

  generateTagMessage = { version -> // default is "Release of ${version}"
    StringBuilder builder = new StringBuilder()
    builder.append('Release of ')
    builder.append(version)
    builder.append('\n\n')
    grgit.log {
      range "v${version.nearest.normal.toString()}^{commit}", 'HEAD'
    }.inject(builder) { bldr, commit ->
      bldr.append('- ')
      bldr.append(commit.shortMessage)
      bldr.append('\n')
    }
    builder.toString()
  }
}
```

### Using the Plugin

The two main concepts used as part of the version inference are:

* A **normal** version in the parlance of semver is `<major>.<minor>.<patch>` without
any pre-release info or build metadata.
* The **nearest** version is determined by finding the shortest commit log between
a tagged version and the current `HEAD`. In cases where there are multiple version
tags with the same distance, they will be sorted according to semver rules and the
one with the highest precedence will be returned.
* **scope** - Changes can be either `MAJOR`, `MINOR`, or `PATCH`. These correspond
to the portions of a semver version `<major>.<minor>.<patch>[.<pre-release>][+<build-metadata>]`
* **stage** - Correspond to stages of development. The entirety of available stages is
the union of `untaggedStages` and `taggedStages` with the addition of `final`. Stages will be
used as part of the pre-release info in a version: `<stage>.<num>`.
  * For untagged stages the `num` will correspond to the number of commits since the nearest
  tagged normal version.
  * For tagged stages the `num` will be incremented from the nearest version if it
  has the same normal component and stage. Otherwise it will be set to 1.

The version is determined using two project properties:

* `release.scope` - defaults to the `patch` if none specified.
* `release.stage` - defaults to the first entry in `untaggedStages`.
** Given `untaggedStages` is a `SortedSet` and semver dictates lexicographical sorting
of non-numeric components, this should be the stage with the lowest precedence.

There are 2 tasks that are added to handle releases:
* `prepare` This will run before any other tasks in the build.
  * If there have been no commits since the nearest version the task will fail.
  * Checks for changes in the repository. If there are any changes they will be
  printed out and the task will fail.
  * Fetches from remote.
  * Checks current branch's tracking status to ensure it isn't behind. If it is
  behind the task will fail.
* `release` - This will run after any tasks specified in `releaseTasks` and the `prepare` task.
  * Tags the version if `stage` is either `final` or in `taggedStages`.
  * Pushes the current branch and, if created, the release tag to the remote.

#### Example Usage

* `./gradlew release -Prelease.scope=major -Prelease.stage=final`
* `./gradlew release -Prelease.stage=rc` - default to `patch` scope
* `./gradlew release -Prelease.scope=minor` - default to `dev` stage
* `./gradlew release` - default to `patch` scope and `dev` stage

The release task does not have to be included for version inference to occur.

NOTE: If preferred, the `release.scope` and/or `release.stage` can be versioned
in the project's `gradle.properties`.

### Version Inference

The version will be inferred as soon as `toString()` is called on the version,
which should correspond to the first usage of the version. It will be inferred
using the `release.scope` and `release.stage` properties, or their corresponding
defaults.

When a version is being inferred the first step is to find the nearest tagged version.

1. All tags in the repository are listed.
  * If the name cannot be parsed as a valid semver version, it is ignored. Prefixed `v`s will be removed.
  * If the tag is not an ancestor of `HEAD`, it is ignored.
1. A commit log is generated between the tag and `HEAD`.
1. The tag with the smallest log is returned.
  * In cases where there are multiple tags with the smallest log, they will be ordered
  according to semver rules and the one with the highest precedence will be returned.

This is completed to determine both the absolute nearest version and the nearest normal
version.

The normal component of the inferred version starts from the nearest
normal version and the component corresponding to **scope** is incremented.

e.g. If the nearest normal version is `1.3.2` and the absolute nearest version is
`1.4.0-milestone.2`. Assume the stage is `rc` in all cases.

| Scope   | Inferred Version |
| ------  | ---------------- |
| `PATCH` | `1.3.3-rc.1`     |
| `MINOR` | `1.4.0-rc.1`     |
| `MAJOR` | `2.0.0-rc.1`     |

The pre-release component is based on the requested `stage`. Untagged stages
are numbered by the count of commits since the nearest normal version. Tagged
stages are numbered in incrementing order within a stage.

e.g. If the nearest normal version is `1.3.2`, the absolute nearest version is
`1.4.0-milestone.2`, and there have been 6 commits since `1.3.2`. Assume
the scope is `MINOR` in all cases.

| Stage       | Inferred Version    |
| ----------- | ------------------- |
| `dev`       | `1.4.0-dev.6`       |
| `milestone` | `1.4.0-milestone.3` |
| `rc`        | `1.4.0-rc.1`        |
| `final`     | `1.4.0`             |

The build-metadata is determined based on `useBuildMetadataForStage` and
`createBuildMetadata`. If any is created it is appended to the version after
a `+`. For example, with the defaults: `1.2.3-rc.1+123abcd`

### Validating @since Tags in Source Code

An additional task (`validateSinceTags`) is added to enforce `@since` tags in
Javadoc/Groovydoc comments. It defaults to checking all `.java` or `.groovy` files
in the `main` source set. This task only runs if `release.enforceSinceTags` is set
to `true`. By default this task will finalize the `read*` tasks.

The task will enforce that any `@since` tags used in the source code correspond to
a version considered valid in the repository.

For example, if the repository has the following tags:
* v0.1.0
* 0.2.1+gibberish
* nonsense (for the purposes of version inference this wouldn't be considered, but
it is here)

Also assume that the user executed `release -Prelease.scope=minor -Prelease.stage=rc`.
The only allowed values for `@since` tags would be:
* 0.1.0
* 0.2.1+gibberish (`v` prefixes should not be used)
* nonsense
* 0.3.0 (can use the target normal version)
* 0.3.0-rc.1 (or the entire inferred version)

```groovy
validateSinceTags {
  source += sourceSets.test.allJava // defaults to sourceSets.main.allJava
}
```
