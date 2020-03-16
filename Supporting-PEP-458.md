# Issues in tuf and securesystemslib to support [PEP 458](https://www.python.org/dev/peps/pep-0458/)

This is a WIP list of issues that may affect the quality of the PEP 458 implementation

## specification

* ~[#90 Clarify timestamp.json METAFILES format](https://github.com/theupdateframework/specification/pull/90)~

## tuf

### P1

* [#994 Refactor `add_target_to_bin` and `remove_target_from_bin`](https://github.com/theupdateframework/tuf/issues/994)
* [#995 `delegate_hashed_bins` must hash a target path as it appears in metadata](https://github.com/theupdateframework/tuf/issues/994)
* [#958 `Repository.writeall()` does not "write all" and may leave repo in inconsistent state](https://github.com/theupdateframework/tuf/issues/958)
* [#964 `Repository.writeall()` may not need to write all dirty roles](https://github.com/theupdateframework/tuf/issues/964)

### P2

* [#983 over-eager error logging](https://github.com/theupdateframework/tuf/issues/983)
* [#967 Improve exception hierarchy](https://github.com/theupdateframework/tuf/issues/967)
* [#548 Misleading: "unsafely update root"](https://github.com/theupdateframework/tuf/issues/548)
* Client and server functionality isn't separated, necessitating that all clients (i.e. `pip`) install a copy of the repository management code
* [#957 Targets' `add_target(s)` methods do not correctly check passed paths](https://github.com/theupdateframework/tuf/issues/957)
* Probably need an `add_target_fileinfo()`

## securesystemslib

### P1

* [#172 `filepath` arg to `generate_and_write_*_keypair` may already exist](https://github.com/secure-systems-lab/securesystemslib/issues/172)

### P2

* [#219 Remove securesystemslib.settings](https://github.com/secure-systems-lab/securesystemslib/issues/219)
* [#191 Revise exception taxonomy](https://github.com/secure-systems-lab/securesystemslib/issues/191)