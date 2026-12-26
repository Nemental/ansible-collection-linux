## [1.5.1](https://github.com/Nemental/ansible-collection-linux/compare/1.5.0...1.5.1) (2026-12-26)


### Bug Fixes

* **diskmgmt:** remove device from task name ([c728701](https://github.com/Nemental/ansible-collection-linux/commit/c7287019a6150ce1ac2fb754dd9a5d52e2fde4f4))
* **fail2ban:** restart instead of reload on config change ([e3bda0a](https://github.com/Nemental/ansible-collection-linux/commit/e3bda0a42c26ca6b80fb6bd421b97128e31a69ba))

# [1.5.0](https://github.com/Nemental/ansible-collection-linux/compare/1.4.0...1.5.0) (2026-09-26)


### Features

* **fail2ban:** new role for fail2ban ([c8a4362](https://github.com/Nemental/ansible-collection-linux/commit/c8a436286eb6b1ce1b86c5da8e0e0b2b46ed62b7))

# [1.4.0](https://github.com/Nemental/ansible-collection-linux/compare/1.3.0...1.4.0) (2026-09-24)


### Bug Fixes

* **diskmgmt:** rm recurse mode and check better fs childs ([2ea7aab](https://github.com/Nemental/ansible-collection-linux/commit/2ea7aab1ea0fd1e53af9164c91df5586601a28a3))


### Features

* **logrotatemgmt:** new role for logrotate ([9711267](https://github.com/Nemental/ansible-collection-linux/commit/9711267dc49baf6980e6da5182695a3e0c259b8a))

# [1.3.0](https://github.com/Nemental/ansible-collection-linux/compare/1.2.0...1.3.0) (2026-07-30)


### Bug Fixes

* **diskmgmt:** mount state arg ([8828008](https://github.com/Nemental/ansible-collection-linux/commit/88280082b9d994d9fb1690067be4eb8da131c15a))


### Features

* **schedulemgmt:** add defaults and systemd unit templates ([0ca748c](https://github.com/Nemental/ansible-collection-linux/commit/0ca748c40a69a1498693ec431b400b39f461df5e))
* **schedulemgmt:** add playbook ([053c7e3](https://github.com/Nemental/ansible-collection-linux/commit/053c7e3ca903497208da017d7c20b29c2d3b98e8))
* **schedulemgmt:** manage systemd timers and prune orphaned units ([2791b8a](https://github.com/Nemental/ansible-collection-linux/commit/2791b8ae420474bbecb99ab292ce1c673e0b402b))

# [1.2.0](https://github.com/Nemental/ansible-collection-linux/compare/1.1.1...1.2.0) (2025-07-19)


### Bug Fixes

* **usermgmt:** add append for user creation ([4462a0c](https://github.com/Nemental/ansible-collection-linux/commit/4462a0c3aa8295d2b61bcdbbec68c1e611567d8c))


### Features

* mgmt of nfs mounts ([1d26c02](https://github.com/Nemental/ansible-collection-linux/commit/1d26c02a456dd8b6812799fecfeb3200f4c38ea4))

## [1.1.1](https://github.com/Nemental/ansible-collection-linux/compare/1.1.0...1.1.1) (2025-05-11)


### Bug Fixes

* **diskmgmt:** added formatting check and uuid disk arg ([fdf64a3](https://github.com/Nemental/ansible-collection-linux/commit/fdf64a34816c37fb35893422092b89ab77d8e491))

# [1.1.0](https://github.com/Nemental/ansible-collection-linux/compare/1.0.1...1.1.0) (2025-05-11)


### Features

* add diskmgmt role with playbook ([93ae7fc](https://github.com/Nemental/ansible-collection-linux/commit/93ae7fc9bac425343be5ecf86cc9d57245a32a57))

## [1.0.1](https://github.com/Nemental/ansible-collection-linux/compare/1.0.0...1.0.1) (2024-11-13)


### Performance Improvements

* ci and lintings ([3c1fcf0](https://github.com/Nemental/ansible-collection-linux/commit/3c1fcf0eab00be2a3e4e43bba9e4e274b7e318ef))

# 1.0.0 (2024-11-11)


### Bug Fixes

* add releaserc ([e78d6a1](https://github.com/Nemental/ansible-collection-linux/commit/e78d6a1586147f7e70df2e54ab83b57d5bcea1c7))


### Features

* add role playbooks ([82508ca](https://github.com/Nemental/ansible-collection-linux/commit/82508caf46ba26cc4ebcc77cf072303ea01eb3c4))
* collection galaxy basics ([aa79a94](https://github.com/Nemental/ansible-collection-linux/commit/aa79a9455d3f3edb9fac81d3a2ea0bd4dd8c092a))
* linting ([9246e3f](https://github.com/Nemental/ansible-collection-linux/commit/9246e3f2b6627c8e3e0ced339918056dbf3cd8ca))
* new release automation ([3c9b6e4](https://github.com/Nemental/ansible-collection-linux/commit/3c9b6e4528e6e594e20850adb8b00913c5b8b458))
* renovate ([4b54b0e](https://github.com/Nemental/ansible-collection-linux/commit/4b54b0ee4c11e7a3d4db8b303d401e5466856062))
* **role:** packagemgmt ([34cf4a4](https://github.com/Nemental/ansible-collection-linux/commit/34cf4a4428b45426b8cf349a970b9d7d21952750))
* **role:** ufw ([05328c5](https://github.com/Nemental/ansible-collection-linux/commit/05328c5f43dceb16ab6d52d3a592a5158798fcab))
* **role:** usermgmt ([62963fd](https://github.com/Nemental/ansible-collection-linux/commit/62963fdf3efa0fdb72fd5c11feb179c06af00a02))

# 1.0.0 (2024-11-08)


### Bug Fixes

* add releaserc ([e78d6a1](https://github.com/Nemental/ansible-collection-linux/commit/e78d6a1586147f7e70df2e54ab83b57d5bcea1c7))


### Features

* add role playbooks ([82508ca](https://github.com/Nemental/ansible-collection-linux/commit/82508caf46ba26cc4ebcc77cf072303ea01eb3c4))
* collection galaxy basics ([aa79a94](https://github.com/Nemental/ansible-collection-linux/commit/aa79a9455d3f3edb9fac81d3a2ea0bd4dd8c092a))
* linting ([9246e3f](https://github.com/Nemental/ansible-collection-linux/commit/9246e3f2b6627c8e3e0ced339918056dbf3cd8ca))
* new release automation ([3c9b6e4](https://github.com/Nemental/ansible-collection-linux/commit/3c9b6e4528e6e594e20850adb8b00913c5b8b458))
* renovate ([4b54b0e](https://github.com/Nemental/ansible-collection-linux/commit/4b54b0ee4c11e7a3d4db8b303d401e5466856062))
* **role:** packagemgmt ([34cf4a4](https://github.com/Nemental/ansible-collection-linux/commit/34cf4a4428b45426b8cf349a970b9d7d21952750))
* **role:** ufw ([05328c5](https://github.com/Nemental/ansible-collection-linux/commit/05328c5f43dceb16ab6d52d3a592a5158798fcab))
* **role:** usermgmt ([62963fd](https://github.com/Nemental/ansible-collection-linux/commit/62963fdf3efa0fdb72fd5c11feb179c06af00a02))

# Nemental\.Linux Release Notes

**Topics**

- <a href="#v1-1-0">v1\.1\.0</a>
    - <a href="#minor-changes">Minor Changes</a>
- <a href="#v1-0-0">v1\.0\.0</a>
    - <a href="#breaking-changes--porting-guide">Breaking Changes / Porting Guide</a>

<a id="v1-1-0"></a>
## v1\.1\.0

<a id="minor-changes"></a>
### Minor Changes

* add some role playbooks

<a id="v1-0-0"></a>
## v1\.0\.0

<a id="breaking-changes--porting-guide"></a>
### Breaking Changes / Porting Guide

* Initial release
