This page presents the process that must be followed to build a release of of libparistraceroute.

# Steps

 * Bump the version number:
   1. in `configure.ac`
   2. in the `.spec` files in `packages/rpm/SPECS/`

 * Tag the release version

```
git tag v0.9
git push --tags
```

 * Build packages (see the appropriate section for more details)

Currently only rpm packages are fully supported and tested:
```
make rpm
```
