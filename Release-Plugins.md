One of the primary features of `gradle-git` is the pair of release plugins that allow you to infer your project's version and manage the tasks executed for your release process.

There are two plugins included:

* `org.ajoberstar.release-base` Provides the basic functionality, but you configure how versions are inferred.
* `org.ajoberstar.release-opinion` Adds an opinionated set of strategies to infer your project's version.

**[Plugins Block Dependency](https://github.com/ajoberstar/gradle-git/wiki#plugin-block-dependency)**

```groovy
plugins {
  // if you want to use the opinionated config
  id 'org.ajoberstar.release-opinion' version '<version>'

  // if you want to configure it to your preferences
  id 'org.ajoberstar.release-base' version '<version>'
}
```

**[Classic Plugin Dependency](https://github.com/ajoberstar/gradle-git/wiki#classic-plugin-dependency)**

```groovy
// if you want to use the opinionated config
apply plugin: 'org.ajoberstar.release-opinion'

// if you want to configure it to your preferences
apply plugin: 'org.ajoberstar.release-base'
```

**NOTE:** Either plugin should only be applied to **one project** as it will apply the inferred version to **all projects** in the build.

## Features

* Configures the project's version based on the inference strategies you (or the opinion plugin) configure.
  * Version isn't inferred until it's used (i.e. `project.version.toString()` is called)
* Adds a `release` task that:
  * Tags the version, if the inference strategy calls for it.
  * Pushes the current branch and all tags to the origin.

## Release Process

Generally you will want to execute other tasks, such as `build`, `uploadArchives`, and/or `publish*` tasks. Use standard Gradle dependencies and task ordering to handle this.

```groovy
tasks.release.dependsOn 'build', 'publishToMyRepo'
```

Execute the release task and (optionally, as noted below) specify the `release.scope` and/or `release.stage` properties.

```groovy
./gradlew release -Prelease.scope=major -Prelease.stage=final
```

## Version Inference

This section focuses on the strategies used by the opinion plugin. For a more general explanation, see [SemVer Support](SemVer Support). Additional pre-built strategies are available in [Strategies](http://ajoberstar.org/gradle-git/docs/groovydoc/index.html?org/ajoberstar/gradle/git/release/opinion/Strategies.html) ([source](https://github.com/ajoberstar/gradle-git/blob/master/src/main/groovy/org/ajoberstar/gradle/git/release/opinion/Strategies.groovy)).

The opinion plugin focuses on providing a [Semantic Version](http://semver.org) based on the current state of your repository and a couple properties (`release.scope` and `release.stage`).

A semantic version consists of `<normal>[-<pre release>][+<build metadata>]`. The **normal** component consists of `<major>.<minor>.<patch>`.

If neither `release.scope` nor `release.stage` is specified and the current `HEAD` in Git is tagged as a version, that version will be used.

Otherwise, the normal component of the version is determined by using one of the following:

1. If `release.scope` is specified, use it to increment the corresponding part of the normal version. Values must be one of `major`, `minor`, or `patch`.
1. If the "nearest" tag in the Git history is a pre-release version, use the normal piece. (e.g. for `2.1.0-rc.1`, use `2.1.0`)
1. Otherwise, act as if `release.scope` is set to `patch`.

The remainder of the version is determined by:

1. If `release.stage` is `final`, use only the normal component of the version. (e.g. `2.1.0`)
1. If `release.stage` is `rc` or `milestone`, use that value and an incremented count in the pre-release component. (e.g. `2.1.0-rc.3`)
1. If `release.stage` is `dev` or not set, use `dev`, the count of commits since the last tagged version, and, if relevant, an indication that the repository has uncommitted changes in the pre-release component. Additionally, the abbreviated commit hash is used as the build metadata component. (e.g. `2.1.0-dev.6+abc123` or `2.1.0-dev.6.uncommitted+abc123`)

## Configuration

For full details, see the API doc for the [extension](http://ajoberstar.org/gradle-git/docs/groovydoc/index.html?org/ajoberstar/gradle/git/release/base/ReleasePluginExtension.html).

```groovy
import org.ajoberstar.grgit.Grgit
import org.ajoberstar.gradle.git.release.opinion.Strategies

release {
  // need to specify the repository to interact with
  grgit = Grgit.open(project.file('.'))

  /*
   * Base plugin adds no strategies.
   * Opinion plugin adds:
   *   RebuildVersionStrategy.INSTANCE
   *   Strategies.DEVELOPMENT (default)
   *   Strategies.PRE_RELEASE
   *   Strategies.FINAL
   */

  // add your own custom strategy
  versionStrategy(new CustomVersionStrategy())
  
  // add an opinionated sample
  versionStrategy Strategies.FINAL

  // set the default, can be one already added or something else
  defaultVersionStrategy = Strategies.SNAPSHOT

  // the approach to creating tags can also be modified
  tagStrategy {
    prefixNameWithV = false // defaults to true
    generateMessage = { version -> "My new version $version.version" }
  }
}
```

## Other Options

There are certainly other options than `gradle-git` for Gradle release plugins. Here are the ones that I am aware of:

- [townsfolk/gradle-release](https://github.com/townsfolk/gradle-release) - designed to work like the Maven Release plugin. If that's what you are looking for, this is your best option.
- [ari/gradle-release-plugin](https://github.com/ari/gradle-release-plugin) - Seems purely oriented around versioning the release and tagging it. Versions are generated dynamically based on current branch or tag.
- [stianh/gradle-release-plugin](https://github.com/stianh/gradle-release-plugin) - Similar approach (and created before) the `ari` plugin. However, as of 4/13/14 it hasn't had any commits in 9 months.
- [netzwerg/gradle-release-plugin](https://github.com/netzwerg/gradle-release-plugin) - Minimal plugin which operates on semantic version kept in `version.txt` file. Updates version, tags repo, pushes current branch ("no surprise" defaults, fully configurable). Runs non-interactively, thus well suited for CI.
