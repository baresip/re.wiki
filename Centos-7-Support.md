We are moving forward to use more C11 features (like atomic). The default gcc on centos 7 is 4.8 and does not support all C11 features.
Options:

- Using clang (`make CC=clang`)
- Using devtoolset (`make CC=/opt/rh/devtoolset-8/root/usr/bin/gcc`)

```
$ yum install centos-release-scl
$ yum install devtoolset-8
$ /opt/rh/devtoolset-8/root/usr/bin/gcc --version
gcc (GCC) 8.3.1 20190311 (Red Hat 8.3.1-3)
```
