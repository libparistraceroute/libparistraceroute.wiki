
`doxygen` allows to build the documentation according to the Doxyfile provided in the libparistraceroute source directory.

You can rebuild or update this file for instance by using `doxywizard` (package `doxygen-gui` under Debian). The current Doxyfile build the HTML documentation and some graphs using graphviz.

# Installation

Under Debian, run as root:

```
aptitude update
aptitude install graphviz doxygen
```

# Build the documentation

Run the following commands:

```
cd ~/git/libparistraceroute
doxygen
```

The documentation is generated in `~/git/libparistraceroute/doc/`.

# Browse the documentation

Go into the documentation directory and run your favorite web browser (for instance `chromium`):

```
cd ~/git/libparistraceroute/doc/html
chromium index.html
```

# Customize the documentation build

This can be useful if you want to for instance LaTeX output, remove the graphviz dependancy, etc.

1) Install `doxywizard`.
  * Debian: run as root:

```
aptitude update
aptitude safe-upgrade
aptitude install doxygen-gui
```

2) Update the `Doxyfile` using `doxywizard`:

```
cd ~/git/libparistraceroute
doxywizard Doxyfile
```

3) Rebuild the documentation:

```
doxygen
```