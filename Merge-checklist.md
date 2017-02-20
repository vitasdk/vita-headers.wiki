Make sure the following is abode by before merging any pull request.

- `db.yml`
  - Prefix kernel functions with `k` (i.e. `ksceBtGetVidPid`).
  - NIDs should be hexa and match `0x[0-9A-F]{8}`.

- `*.h`
  - **No license header**, the [MIT license](https://github.com/vitasdk/vita-headers/blob/master/LICENSE.md) is at the root of the project.
  - Documentation header ([\usergroup](https://github.com/vitasdk/vita-headers/blob/master/include/psp2/appmgr.h#L1-L4) or [\kernelgroup](https://github.com/vitasdk/vita-headers/blob/master/include/psp2kern/ctrl.h#L1-L4)).
  - The group should be defined in [`definitions.dox`](https://github.com/vitasdk/vita-headers/blob/master/docs/definitions.dox).