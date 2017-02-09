Make sure the following is abode by before merging any pull request.

- `db.yml`
  - Prefix kernel functions with `k` (i.e. `ksceBtGetVidPid`).
  - NIDs should be hexa and match `0x[0-9A-F]{8}`.

- `*.h`
  - [MIT license](https://github.com/vitasdk/vita-headers/blob/3d477db7995f06c54964f0e01d0ed20012b35ab4/include/psp2/kernel/rng.h#L10-L30), **not** MPL
  - Documentation header ([\usergroup](https://github.com/vitasdk/vita-headers/blob/master/include/psp2/appmgr.h#L1-L4) or [\kernelgroup](https://github.com/vitasdk/vita-headers/blob/master/include/psp2kern/ctrl.h#L1-L4)).
  - The group should be defined in [`definitions.dox`](https://github.com/vitasdk/vita-headers/blob/master/docs/definitions.dox).