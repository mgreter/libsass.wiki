## www-misc/libsass/libsass-9999.ebuild
```ebuild
# Copyright 2010-2011 Gentoo Foundation
# Distributed under the terms of the GNU General Public License v2
# $Header: $
EAPI=4

inherit eutils git-2 autotools

DESCRIPTION="A C/C++ implementation of a Sass compiler."
HOMEPAGE="http://libsass.org/"
EGIT_PROJECT='libsass'
EGIT_REPO_URI="https://github.com/sass/libsass.git"
LICENSE="MIT"
SLOT="0"
KEYWORDS=""
IUSE=""
DEPEND=""
RDEPEND="${DEPEND}"
DEPEND="${DEPEND}"

src_prepare() {
   eautoreconf
}

```

## main.cpp
```C

#include <stdio.h>
#ToDo: use new API "sass_context.h"
#include "libsass/sass_interface.h"

int main()
{
    sass_file_context *ctx = sass_new_file_context();

    ctx->input_path = "test.scss";

    int status = sass_compile_file(ctx);
    if (ctx->error_status == 0) {
        puts(ctx->output_string);
    } else {
        puts(ctx->error_message);
    }

    sass_free_file_context(ctx);

    return 0;
}

```

## compile test
```bash
gcc -c main.cpp -o main.o
g++ -o libsass main.o -lsass
./libsass
```