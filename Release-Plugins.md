**NOTE:** See the new [doc](release plugins 1.x)

`gradle-git` provides both base and an opinionated plugin to manage a project's release.

## Other Options

There are certainly other options than `gradle-git` for Gradle release plugins. Here are the ones that I am aware of:

- [townsfolk/gradle-release](https://github.com/townsfolk/gradle-release) - designed to work like the Maven Release plugin. If that's what you are looking for, this is your best option.
- [ari/gradle-release-plugin](https://github.com/ari/gradle-release-plugin) - Seems purely oriented around versioning the release and tagging it. Versions are generated dynamically based on current branch or tag.
- [stianh/gradle-release-plugin](https://github.com/stianh/gradle-release-plugin) - Similar approach (and created before) the `ari` plugin. However, as of 4/13/14 it hasn't had any commits in 9 months.

## Approach of gradle-git Release Plugins

Plugins:

- [org.ajoberstar.release-base](org.ajoberstar.release-base)
- [org.ajoberstar.release-opinion](org.ajoberstar.release-opinion)

Packages in `org.ajoberstar.gradle.git.release`:

- `base` - provides the general structure for how the release process works. Primarily oriented around version inference, tagging and pushing the changes. Additional tasks can be added as dependencies, as needed.
- `opinion` - provides a set of sample strategies and a plugin configuring the base with a specific subset of them.
- `semver` - building upon the base with classes that can infer classes within the confines of [Semantic versioning](http://semver.org).