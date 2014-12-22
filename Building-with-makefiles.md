Building with makefiles
==

### Prepare the sources
```
git clone https://github.com/sass/libsass.git
```

### Compile a static build
```
BUILD="static" make -C libsass -j5
```

### Compile a shared build
```
BUILD="shared" make -C libsass -j5
```
