# LD

See what libs an executable may be looking for:

```shell
LD_DEBUG=libs /usr/local/aws-cli/v2/dist/aws --version
```

NOTE: The linker will output lines showing the exact order of directories it
checks for.


Check the binary's hardcoded search path (RPATH/RUNPATH):

```shell
readelf -d /usr/local/aws-cli/v2/dist/aws | grep -E 'RPATH|RUNPATH'
```

NOTE: In this case, (Normally, AWS CLI v2 sets $ORIGIN so it looks in its own
dist/ directory first. If you symlinked /usr/local/bin/aws instead of using
AWS's wrapper script, or if readelf shows no RPATH, $ORIGIN may resolve
incorrectly.)


Check the compiled-in default paths of your custom glibc linker.

```shell
/lib/ld-linux-x86-64.so.2 --help
```


Search for a specific lib:

```shell
ldconfig -p | grep libz.so.1
```
