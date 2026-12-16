# Changelog

## [0.11.0](https://github.com/hostinger/ansible-collection-common/compare/v0.10.0...v0.11.0) (2026-12-16)


### Features

* add zizmor unpinned-action check ([#49](https://github.com/hostinger/ansible-collection-common/issues/49)) ([248fc86](https://github.com/hostinger/ansible-collection-common/commit/248fc86cd63af9d44f80b09731ab2e3de12e6142))
* Update CODWOENERS ([#43](https://github.com/hostinger/ansible-collection-common/issues/43)) ([fa45f7d](https://github.com/hostinger/ansible-collection-common/commit/fa45f7da080efd72f00ec73bbba7b54e505e1337))


### Reverts

* remove zizmor stub (public repo can't call private reusable workflow) ([#50](https://github.com/hostinger/ansible-collection-common/issues/50)) ([fa86de3](https://github.com/hostinger/ansible-collection-common/commit/fa86de3d7c078c749723e2808b17b6ee473bd0e3))

## [0.10.0](https://github.com/hostinger/ansible-collection-common/compare/v0.9.2...v0.10.0) (2026-09-07)


### Features

* **registry:** Bump to v3.1.1 ([#33](https://github.com/hostinger/ansible-collection-common/issues/33)) ([2df8dc4](https://github.com/hostinger/ansible-collection-common/commit/2df8dc44c12a987707ed5b4e093ea307ad83af0e))


### Bug Fixes

* **registry:** Use a separate systemd unit per registry instance ([#31](https://github.com/hostinger/ansible-collection-common/issues/31)) ([ed0433d](https://github.com/hostinger/ansible-collection-common/commit/ed0433d17dbd317a19dad703395fa306b2125270))

## [0.9.2](https://github.com/hostinger/ansible-collection-common/compare/v0.9.1...v0.9.2) (2026-02-06)


### Bug Fixes

* **registry:** Template registry name in tasks and handlers ([#28](https://github.com/hostinger/ansible-collection-common/issues/28)) ([bacf31a](https://github.com/hostinger/ansible-collection-common/commit/bacf31ae5b578d0daa0712be56ef6fcc71666815))

## [0.9.1](https://github.com/hostinger/ansible-collection-common/compare/v0.9.0...v0.9.1) (2026-02-06)


### Bug Fixes

* CODEOWNERS ([#26](https://github.com/hostinger/ansible-collection-common/issues/26)) ([453f10b](https://github.com/hostinger/ansible-collection-common/commit/453f10b875012ec9a7b4b5120cc65b846fd846c2))
* **registry:** Flush handlers at the end of role ([15184b2](https://github.com/hostinger/ansible-collection-common/commit/15184b258adda46dcca545609e8505e3c1631222))
* **registry:** Update version to 3.0.0 ([992bc9c](https://github.com/hostinger/ansible-collection-common/commit/992bc9c1658d0290742adbae90177a6a40ed1ccc))

## [0.9.0](https://github.com/hostinger/ansible-collection-common/compare/v0.8.0...v0.9.0) (2024-06-21)


### Features

* Add rclone role ([#19](https://github.com/hostinger/ansible-collection-common/issues/19)) ([b913366](https://github.com/hostinger/ansible-collection-common/commit/b913366748de35686abc3871ed73316608434ae7))

## [0.8.0](https://github.com/hostinger/ansible-collection-common/compare/v0.7.0...v0.8.0) (2024-06-21)


### Features

* Add mount role ([#17](https://github.com/hostinger/ansible-collection-common/issues/17)) ([6a6c385](https://github.com/hostinger/ansible-collection-common/commit/6a6c385e90fbde0d9de65243ebe3b66403026aa2))

## [0.7.0](https://github.com/hostinger/ansible-collection-common/compare/v0.6.1...v0.7.0) (2024-06-09)


### Features

* Add seaweedfs role ([#15](https://github.com/hostinger/ansible-collection-common/issues/15)) ([c6e5bb5](https://github.com/hostinger/ansible-collection-common/commit/c6e5bb58a6ce35c847b1ee70d807767938a02bb1))

## [0.6.1](https://github.com/hostinger/ansible-collection-common/compare/v0.6.0...v0.6.1) (2023-12-18)


### Bug Fixes

* **roles/registry:** Add garbage collection cronjob ([#12](https://github.com/hostinger/ansible-collection-common/issues/12)) ([4b53735](https://github.com/hostinger/ansible-collection-common/commit/4b537351dfc28caafd9942bf682c800b68616363))

## [0.6.0](https://github.com/hostinger/ansible-collection-common/compare/v0.5.0...v0.6.0) (2023-11-21)


### Features

* Add tc_redirect_tap role ([#10](https://github.com/hostinger/ansible-collection-common/issues/10)) ([db86ce1](https://github.com/hostinger/ansible-collection-common/commit/db86ce1d171432a37224627928aed6868c45ec73))


### Bug Fixes

* **roles/nerdctl_login:** Always login to registry ([0a2a232](https://github.com/hostinger/ansible-collection-common/commit/0a2a232b7011b5135a263607483a6bfb6d5727ab))

## [0.5.0](https://github.com/hostinger/ansible-collection-common/compare/v0.4.0...v0.5.0) (2023-11-12)


### Features

* Add registry role ([#8](https://github.com/hostinger/ansible-collection-common/issues/8)) ([5f05790](https://github.com/hostinger/ansible-collection-common/commit/5f05790602781c6b26b90a98a805e1de0bc1424e))

## [0.4.0](https://github.com/hostinger/ansible-collection-common/compare/v0.3.0...v0.4.0) (2023-11-10)


### Features

* Add lvm role ([#6](https://github.com/hostinger/ansible-collection-common/issues/6)) ([493a0b7](https://github.com/hostinger/ansible-collection-common/commit/493a0b73796bea1dede1d1710588b9524d8fc3bc))

## [0.3.0](https://github.com/hostinger/ansible-collection-common/compare/v0.2.0...v0.3.0) (2023-11-10)


### Features

* Add nerdctl_login role ([#4](https://github.com/hostinger/ansible-collection-common/issues/4)) ([169cef8](https://github.com/hostinger/ansible-collection-common/commit/169cef870080c6530961c3e34d7eef616920750b))

## [0.2.0](https://github.com/hostinger/ansible-collection-common/compare/v0.1.0...v0.2.0) (2023-11-09)


### Features

* Add nerdctl role ([ffb89d5](https://github.com/hostinger/ansible-collection-common/commit/ffb89d57540a7af44173363eca10e3f7da0fed66))

## 0.1.0 (2023-11-09)


### Features

* **ci:** Add test workflow ([#1](https://github.com/hostinger/ansible-collection-common/issues/1)) ([3ba2c6f](https://github.com/hostinger/ansible-collection-common/commit/3ba2c6f48d6c993794ae6bc6ae4916978c4e5690))
* Initial commit ([eec9635](https://github.com/hostinger/ansible-collection-common/commit/eec96359db09662b5058ae53987b2498b4945adb))
