The base plugin provides all of the functionality for the release process to be performed, but leaves the behavior for the script author to configure.

## Applying the Plugin

```groovy
buildscript {
  repositories {
    // jcenter()
    mavenCentral()
  }
  dependencies {
    classpath 'org.ajoberstar:gradle-git:<version>'
  }
}

apply plugin: 'org.ajoberstar.release-base'
```

## Core Functionality

There are two core pieces of behavior:

- Version inference
- Release execution

## Version Inference

The base plugin sets the project's version to a `DelayedVersion` which will execute inference when the `toString()` method is called on the version. This means that version will be inferred as early as it is needed by any of your project's build behavior.

Before the version is inferred changes will be fetched from the remote repository.

Versions are inferred using a [VersionStrategy](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/release/base/VersionStrategy.html). Strategies include two pieces of behavior that base their results on the Gradle project and its Git repository:
- A `selector` method that decides whether the strategy should be used.
- An `infer` method that determines the version to use for the build.

Multiple strategies can be configured on the plugin's extension, and one will be chosen by executing the strategies' `selector` methods in order until one returns `true`. Additionally, a default strategy can be configured in case all of the strategies return `false` from their `selector` methods.

The `semver` package provides a configurable strategy and supporting classes to infer versions that comply with [Semantic Versioning](http://semver.org).

The `opinion` package provides some example strategies, but they can also be completely custom allowing any behavior needed for a project's use case.

## Release Execution

The base plugin will also add a `release` task that performs the release.

1. The version will be inferred, if it hasn't already.
2. If the inferred version should be tagged, a tag will be created.
3. The current branch and the newly created tag, if any, will be pushed to the configured remote repository.

Most project's will want other tasks executed as part of the release. These should be configured by adding dependencies to the `release` task.

Please note that the `release` extension shadows the `release` task requiring references to the task to use `tasks.release`.

```groovy
tasks.release.dependsOn 'build', 'publishToMyRepo'
```

## Configuration

For full details, see the API doc for the [extension](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/release/base/ReleasePluginExtension.html).

```groovy

import org.ajoberstar.gradle.grgit.Grgit
import org.ajoberstar.gradle.git.release.semver.SemVerStrategy
import org.ajoberstar.gradle.git.release.opinion.Strategies

release {
  // need to specify the repository to interact with
  grgit = Grgit.open(project.file('.'))

  // no strategies are added by the base plugin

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
