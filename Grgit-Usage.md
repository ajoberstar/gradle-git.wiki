For typical use cases of interacting with a Git repo, you should apply the `org.ajoberstar.grgit` plugin. This plugin makes a `grgit` property available to all projects (so you should only apply it once). It will be configured to search for a repo starting from the `rootDir` of the build's root project, using Git's normal rules for looking up the directory structure.

**Plugins Block Dependency**

```groovy
plugins {
  id 'org.ajoberstar.grgit' version '<version>'
}
```

**Classic Dependency**

```groovy
apply plugin: 'org.ajoberstar.grgit'
```

Once you have the plugin applied, you can create your own tasks or otherwise interact with the Git repo, as needed.

```groovy
version = "1.0.0-${grgit.head().abbreviatedId}"

task tagRelease {
  description = 'Tags the current head with the project's version.'
  doLast {
    grgit.tag.add {
      name = version
      message = "Release of ${version}"
    }
  }
}
```

For details on the available methods/properties see the API docs of
[Grgit](http://ajoberstar.org/grgit/docs/groovydoc/index.html?org/ajoberstar/grgit/Grgit.html).
Examples of how to use each operation are provided there.

### Authentication

Grgit provides multiple ways to authenticate with remote repositories. If using hardcoded credentials, it is suggested to use the system properties rather than including them in the repository.

See Grgit's [AuthConfig](http://ajoberstar.org/grgit/docs/groovydoc/org/ajoberstar/grgit/auth/AuthConfig.html) docs for information on the
various authentication options.

Methods that produce a `Grgit` instance, which includes `clone`, `init`, and `open`, all take a `Credentials` instance if
you want to provide hardcoded credentials programmatically.
