Building on top of the structure provided by the [base plugin](org.ajoberstar.release-base), the opinion plugin provides an opinionated set of defaults allowing you to use the plugin (almost) out of the box.

## Apply the Plugin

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

apply plugin: 'org.ajoberstar.release-opinion'
```

## Defaults

- Strategies
  - [Strategies.DEVELOPMENT]() (default)
  - [Strategies.PRE_RELEASE]()
  - [Strategies.FINAL]()
- Tag Strategy
  - Leaves `prefixNameWithV` set to `true`.
  - Changes `generateMessage` to create a listing of all commits using the oneline message from each.

## Configuration

The only pieces of configuration needed are:

- Setting the `Grgit` instance the plugin should use to interact with the Git repository.
- Adding any desired dependencies to the `release` task.

```groovy
import org.ajoberstar.grgit.Grgit

release {
  grgit = Grgit.open(project.file('.'))
}

tasks.release.dependsOn 'build', 'publishToMyRepo'
```

## Sample

```groovy:github:ajoberstar/gradle-git/master/src/test/groovy/org/ajoberstar/gradle/git/release/opinion/StrategiesSpec.groovy```

