If using ["Classic" Plugin Dependency](https://github.com/ajoberstar/gradle-git/wiki#classic-plugin-dependency):
```groovy
apply plugin: 'org.ajoberstar.github-pages'
```

No additional dependency information is required if using [Plugin Portal Dependency](https://github.com/ajoberstar/gradle-git/wiki#plugin-portal-dependency).

Configuration:
```groovy
githubPages {
  repoUri = '...'
  pages {
    from javadoc
  }
}
```

See the [GithubPagesPluginExtension](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/ghpages/GithubPagesPluginExtension.html) docs for information on the defaults.

The plugin adds a single `publishGhPages` task that will clone the
repository, copy in the files in the `pages` `CopySpec`, add all of
the changes, commit, and push back to the remote.
