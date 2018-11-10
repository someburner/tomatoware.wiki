### 1. git build fails with tar.h issue

If you are rebuilding git and `tar.h` is already installed in `mmc/include/tar.h`, git will fail. Rename `tar.h` to `tar.h.bk` and it will succeed, then rename it back.