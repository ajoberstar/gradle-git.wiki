For publishing to a Github Pages site, apply the `org.ajoberstar.github-pages` plugin.

**[Plugins Block Dependency](https://github.com/ajoberstar/gradle-git/wiki#plugin-block-dependency)**

```groovy
plugins {
  id: 'org.ajoberstar.github-pages' version: '<version>'
}
```

**[Classic Plugin Dependency](https://github.com/ajoberstar/gradle-git/wiki#classic-plugin-dependency)**

```groovy
apply plugin: 'org.ajoberstar.github-pages'
```



[Configuration](http://ajoberstar.org/gradle-git/docs/groovydoc/org/ajoberstar/gradle/git/ghpages/GithubPagesPluginExtension.html)

```groovy
githubPages {
  repoUri = 'git@github.com:username/repo.git' // defaults to this project's origin URI
  targetBranch = 'some-branch' // defaults to gh-pages  
  pages {
    from javadoc
    // by default this will copy into the root of the gh-pages branch and delete any previous files
    // customizing the destination will only delete files within that target dir
    into "docs/${version}"
  }
}
```

The plugin adds a single `publishGhPages` task that will clone the
repository, copy in the files in the `pages` `CopySpec`, add all of
the changes, commit, and push back to the remote.
