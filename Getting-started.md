_Welcome to the Stencila wiki! This is a place for documentation that will eventually get incorporated into our main documentation. It's a place for people who haven't yet got the hang of Github to contribute documentation or for quickly writing docs outside of our usual Pull Request review process._

Tips for getting started with Stencila Desktop and Stencila package for R, Python and Node.js.

## Stencila Desktop

The Stencila Desktop is the main application that you'll use to read and write Stencila Documents. It's available as a binary executable for Linux, Mac and Windows.

### Linux

Download the AppImage file for the latest [Stencila Desktop release]( https://github.com/stencila/desktop/releases) then,

- double click on it and click yes to "Make executable and run". 
- or, at the command line,

```bash
$ chmod a+x stencila-desktop-*.AppImage
$ ./stencila-desktop-*.AppImage
```
[AppImage](http://appimage.org/) is a format for distributing applications for Linux and, on most distributions, will not require the installation of any dependencies.

### Mac

Download the `.dmg` file for the latest [Stencila Desktop release]( https://github.com/stencila/desktop/releases) then,

- double click the .dmg to make its content available (name will show up in the Finder sidebar)
- drag the application from the .dmg window into /Applications to install (may need an administrator password)
- wait for the copy process to finish
- eject the .dmg (by clicking the eject button in the Sidebar)

Thanks to [patrix](https://apple.stackexchange.com/a/64848) for these instructions.

## Stencila Docker images

If you have Docker installed our [stencila/alpha](https://hub.docker.com/r/stencila/alpha/) Docker image is the easiest way to get started with execution contexts for Python, R and Node.js.

```sh
docker run -p 2000:2000 stencila/alpha
```

## Stencila R Package

The R package isn't on CRAN yet, but you can install it using the [`devtools`](https://github.com/hadley/devtools) package,

```r
devtools::install_github("stencila/r")
```

Then install the package's manifest so that it can be found by the Stencila Desktop and Stencila packages for other languages,

```r
stencila:::install()
```

## Stencila Python package

The Python package isn't on PyPI yet, but you can install using pip:

```bash
pip install --user https://github.com/stencila/py/archive/master.zip
```

Then install the package's manifest so that it can be found by the Stencila Desktop and Stencila packages for other languages,

```python
import stencila
stencila.install()
```

## Stencila Node.js package

The Node.js package is on NPM so just,

```bash
npm install stencila-node
```

Then install the package's manifest so that it can be found by the Stencila Desktop and Stencila packages for other languages,

```bash
node -e "require('stencila-node').install()"
```