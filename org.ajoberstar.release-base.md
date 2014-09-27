The base plugin provides all of the functionality for the release process to be performed, but leaves the behavior for the script author to configure.

## Core Functionality

There are two core pieces of behavior:

- Version inference
- Release execution

## Version Inference

The base plugin sets the project's version to a `DelayedVersion` which will execute inference when the `toString()` method is called on the version. This means that version will be inferred as early as it is needed by any of your project's build behavior.

Versions are inferred using a `VersionStrategy`. Strategies include two pieces of behavior that base their results on the Gradle project and its Git repository:
- A `selector` method that decides whether the strategy should be used.
- An `infer` method that determines the version to use for the build.

Multiple strategies can be configured on the plugin's extension and one will be chosen by executing the `selector` methods in order until one returns `true`. Additionally, a default strategy can be configured in case all of the strategies return `false` from their `selector` methods.

The `opinion` package provides some example strategies, but they can also be completely custom allowing any behavior needed for a project's use case.

## Release Execution

## Configuration

See the API doc for the [extension](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/release/base/ReleasePluginExtension.html).