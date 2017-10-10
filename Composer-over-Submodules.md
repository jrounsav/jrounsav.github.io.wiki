# Faculty Pages Composer Solution

The package manager "Composer" has been reviewed as a candidate for simplifying the build process since it removes the need to keep track of git submodules in the faculty websites repo when doing work in one of the submodules.

With Composer's Multi-Framework Composer Library Installer Apps & Design should be able to install and configure all dependencies via json files in the root and contrib repositories on github.

With a package manager in mind it may be more efficient to redefine the repository stucture of the faculty websites repositories.

### Composer Library Installer Repo

https://github.com/composer/installers

### Ex. Root Repo JSON

Inside the root of the repository a "composer.json" file needs to be defined. Along with the standard config specs something like the following JSON would be added to specify the install path in the main repo.

```
{
    "extra": {
        "installer-paths": {
            "{$name}/": ["ASU/open-scholar-custom", "vendor/package"]
        }
    }
}
```

### Ex. Contrib Repo JSON

composer.json files will also need to be defined for contributing repositories. The following would be added along with the regular required declarations.

This JSON specifies the use of composer/installers, the name of the package, as well as the name of the folder that the repo contents are installed to (sites)

```
{
    "name": "ASU/open-scholar-custom",
    "type": "drupal-core",
    "require": {
        "composer/installers": "~1.0"
    },
    "extra": {
    	"installer-name":"sites"
    }
}

```

### Continued

The above examples are only partial implementations of the actual solution. The packages need to be fully defined in the repositories and the repository privacy needs to be taken into account.

The following links are resources that were being used during research.

* https://getcomposer.org/doc/05-repositories.md
* https://getcomposer.org/doc/faqs/how-do-i-install-a-package-to-a-custom-path-for-my-framework.md

