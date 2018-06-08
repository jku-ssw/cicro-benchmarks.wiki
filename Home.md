# Tiny C Compiler 0.9.27
## Compile-time build fails
* andikleen-snappy-c_test: unsupported builtin `__builtin_ctz`
* Kazade.kazmath: compile error: `vec2.h:33: error: ',' expected (got ")")`
* RoaringBitmap.CRoaring: 'x86intrin.h' not found
* cloudwu.cstring: unsupported builtins `__sync_add_and_fetch`, `__sync_sub_and_fetch`, `__sync_val_compare_and_swap`, `__sync_bool_compare_and_swap`, `__sync_lock_test_and_set`, and `__sync_lock_release`
* ferreiradaselva.mathc: undefined symbols `matrix_identity`, `matrix_zero`, and `quaternion_rotation_matrix`
* flame.blis: `bli_cpuid.h:102: error: include file 'cpuid.h' not found`
* kylophone.spectrophoto: `include file 'emmintrin.h' not found`
* lemire.simdcomp: `lemire-simdcomp/include/portability.h:7: error: include file 'iso646.h' not found`
* libart.tree: `error: 'art_size' defined twice`, unsupported builtin `__builtin_ctz`
* ludocode.mpack: `mpack-platform.h:788: error: 'mpack_realloc' defined twice` (and others)
* mongodb.libbson: `src/bson/bson-oid.c:289: error: identifier expected`
* prideout.heman: `src/image.h:28: error: 'smoothstep' defined twice`
* snappy_c.compress_uncompress: unsupported builtin `__builtin_clz`
* wbhart.bsdnt: unsupported builtin `__builtin_clzl`
* yosefk.checkedthreads: unsupported builtins `__sync_fetch_and_sub` and `__sync_fetch_and_add`

## Run-time errors
* kbranigan-cJSON
* khovratovich-Argon2
* quartzjer-js0n
* troydhanson-tpl