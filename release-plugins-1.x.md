One of the primary features of `gradle-git` is the pair of release plugins that allow you to infer your project's version and manage the tasks executed for your release process.

There are two plugins included:

* [org.ajoberstar.release-base](release-base) Provides the basic functionality, but you configure how versions are inferred.
* [org.ajoberstar.release-opinion](release-opinion) Adds an opinionated set of strategies to infer your project's version.

## Features

* Configures the project's version based on the inference strategies you (or the opinion plugin) configure.
  * Version isn't inferred until it's used (i.e. `project.version.toString()` is called)
* Adds a `release` task that:
  * Tags the version, if the inference strategy calls for it.
  * Pushes the current branch and all tags to the origin.

## Configuration

For full details, see the API doc for the [extension](http://ajoberstar.org/gradle-git/docs/groovydoc/index.html?org/ajoberstar/gradle/git/release/base/ReleasePluginExtension.html).

```groovy
import org.ajoberstar.grgit.Grgit
import org.ajoberstar.gradle.git.release.semver.SemVerStrategy
import org.ajoberstar.gradle.git.release.opinion.Strategies

release {
  // need to specify the repository to interact with
  grgit = Grgit.open(project.file('.'))

  /*
   * Base plugin adds no strategies.
   * Opinion plugin adds:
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

## Release Process

Generally you will want to execute other tasks, such as `build`, `uploadArchives, and/or `publish*` tasks. Use standard Gradle dependencies and task ordering to handle this.

```groovy
tasks.release.dependsOn 'build', 'publishToMyRepo'
```

## Version Inference

