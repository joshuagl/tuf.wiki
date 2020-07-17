# Issues in tuf and securesystemslib to support [PEP 458](https://www.python.org/dev/peps/pep-0458/)

This is a WIP list of issues that may affect the quality of the PEP 458 implementation

## specification

* ~[#90 Clarify timestamp.json METAFILES format](https://github.com/theupdateframework/specification/pull/90)~

## tuf

### P0 (blocking PEP 458 implementation progress)

* [#1048 support updating individual metadata upon addition of target file](https://github.com/theupdateframework/tuf/issues/1048)
* ~[#1045 load_repository() does not load correctly Targets objects of delegated roles](https://github.com/theupdateframework/tuf/issues/1045)~
* [#574 Reading some attributes of a delegated targets role after loading a repository throws a KeyError](https://github.com/theupdateframework/tuf/issues/574) – *WIP*
* ~[#1046 load_repository does not load target file info for delegated targets metadata](https://github.com/theupdateframework/tuf/issues/1046)~
* ~[#1009 Support abstract files and directories](https://github.com/theupdateframework/tuf/issues/1009)~
* ~[#1010 Problems running tuf unit tests against local version of securesyslib](https://github.com/theupdateframework/tuf/issues/1010)~
* ~[#957 Targets' `add_target(s)` methods do not correctly check passed paths](https://github.com/theupdateframework/tuf/issues/957)~
* ~[#994 Refactor `add_target_to_bin` and `remove_target_from_bin`](https://github.com/theupdateframework/tuf/issues/994)~
* ~[#1003 Take fileinfo kwarg in add_target and add_target_to_bin methods](https://github.com/theupdateframework/tuf/issues/1003)~
* ~[#1004 Take use_existing_fileinfo kwarg in write and writeall methods](https://github.com/theupdateframework/tuf/issues/1004)~
* ~[#1005 Fix performance issues in delegate_hashed_bins](https://github.com/theupdateframework/tuf/issues/1005)~ Quick fix landed, though underlying issues remain.

### P1

* [#1079 Updater: mirrors configuration tweaks](https://github.com/theupdateframework/tuf/issues/1079)
* [#1080 Updater: Way to disable hash prefix for consistent_snapshot](https://github.com/theupdateframework/tuf/issues/1080)
* ~[#995 `delegate_hashed_bins` must hash a target path as it appears in metadata](https://github.com/theupdateframework/tuf/issues/994)~

### P2

* [#983 over-eager error logging](https://github.com/theupdateframework/tuf/issues/983)
* [#967 Improve exception hierarchy](https://github.com/theupdateframework/tuf/issues/967)
* [#548 Misleading: "unsafely update root"](https://github.com/theupdateframework/tuf/issues/548)
* Client and server functionality isn't separated, necessitating that all clients (i.e. `pip`) install a copy of the repository management code
* [#958 `Repository.writeall()` does not "write all" and may leave repo in inconsistent state](https://github.com/theupdateframework/tuf/issues/958) – *deferred*
* [#964 `Repository.writeall()` may not need to write all dirty roles](https://github.com/theupdateframework/tuf/issues/964) - *deferred*

## securesystemslib

### P0 (blocking PEP 458 implementation progress)

* ~Support abstract files and directories and update code for file operations (see [TUF #1009](https://github.com/theupdateframework/tuf/issues/1009))~

### P1

* [#172 `filepath` arg to `generate_and_write_*_keypair` may already exist](https://github.com/secure-systems-lab/securesystemslib/issues/172)

### P2

* [#219 Remove securesystemslib.settings](https://github.com/secure-systems-lab/securesystemslib/issues/219)
* [#191 Revise exception taxonomy](https://github.com/secure-systems-lab/securesystemslib/issues/191)