# AArch64 shared library build

I used the Buildroot AArch64 cross-toolchain (`aarch64-linux-`, GCC 13.3.0) and built both files with `make clean && make`.

I set `RPATH` to `$ORIGIN` so the runtime loader (`/lib/ld-linux-aarch64.so.1`) can find `libmessage.so` beside `hello` after copying both files to a compatible target.

Issues I had:
I fixed the linker flags by removing spaces after commas and moved the `clean` command to its own tab-indented line.

## Build and inspection logs

I ran these commands in Bash from `hello-shared/` with `CROSS_COMPILE=aarch64-linux-`. Both commands returned status 0.

```bash
export CROSS_COMPILE=aarch64-linux-
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log

make inspect 2>&1 | tee inspect.log
inspect_status=${PIPESTATUS[0]}
printf 'Inspect exit status: %d\n' "$inspect_status" | tee -a inspect.log
```
