Building on Max OS X
==


## Homebrew

You can install the latest version of libsass quite easily with brew.

    brew install --HEAD libsass

To update this, do:

    brew reinstall --HEAD libsass

Brew will build static and shared libraries, and a `libsass.pc` file in `/usr/local/lib/pkgconfig`.

To use `libsass.pc`, make sure this path is in your `PKG_CONFIG_PATH`

    export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig

## Manually

You will want to make sure your build tools for OS X are installed.

    xcode-select --install

See the linux instructions [[Building-with-autotools]] or [[Building-with-makefiles]]