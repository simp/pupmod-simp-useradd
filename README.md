[![License](https://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/73/badge)](https://bestpractices.coreinfrastructure.org/projects/73)
[![Puppet Forge](https://img.shields.io/puppetforge/v/simp/useradd.svg)](https://forge.puppetlabs.com/simp/useradd)
[![Puppet Forge Downloads](https://img.shields.io/puppetforge/dt/simp/useradd.svg)](https://forge.puppetlabs.com/simp/useradd)
[![Build Status](https://travis-ci.org/simp/pupmod-simp-useradd.svg)](https://travis-ci.org/simp/pupmod-simp-useradd)

#### Table of Contents

1. [Breaking changes in 5.0.0](#breaking-changes-in-500)
1. [Breaking changes in 4.0.0](#breaking-changes-in-400)
1. [Description](#description)
2. [Setup - The basics of getting started with useradd](#setup)
    * [What useradd affects](#what-useradd-affects)
    * [Beginning with useradd](#beginning-with-useradd)
3. [Usage - Configuration options and additional functionality](#usage)
4. [Reference - An under-the-hood peek at what the module is doing and how](#reference)
5. [Limitations - OS compatibility, etc.](#limitations)
6. [Deprecations](#deprecations)
7. [Development - Guide for contributing to the module](#development)
    * [Acceptance Tests - Beaker env variables](#acceptance-tests)


## Breaking changes in 5.0.0

`simp:defaults` no longer manages two files that restrict nothing on a stock
EL8, EL9 or EL10 host. Files already on a node are left as they are.

* **`/etc/securetty`**: only `pam_securetty` reads it, and no packaged PAM
  service uses that module. If you added `pam_securetty` to a PAM service, set
  the entries yourself, or new hosts won't have the file and `pam_securetty`
  will let root log in from any tty:

  ```yaml
  useradd::securetty_entries:
    tty0: {}
    tty1: {}
    tty2: {}
    tty3: {}
    tty4: {}
  useradd::purge_securetty: true
  useradd::securetty_mode: '0400'
  ```

* **`/etc/sysconfig/init`**: only the legacy SysV init script functions, from
  the `initscripts` package, read it, to format their output. The
  `useradd::sysconfig_init` parameters that manage it still work, but are
  deprecated. `single_user_login` still writes the emergency and rescue
  drop-ins, and no longer writes `SINGLE` to this file.

On EL8 and EL9, `simp:defaults` also raises `SHA_CRYPT_MIN_ROUNDS` and
`SHA_CRYPT_MAX_ROUNDS` to 100000. The earlier 5000 and 10000 were below the
maximum EL9 ships. On EL10 it no longer sets either key, and its `login.defs`
purge removes them: with `ENCRYPT_METHOD SHA512`, either one makes `chpasswd`
hang.


## Breaking changes in 4.0.0

### A bare include manages nothing

`include useradd` no longer writes any file. Each setting is managed only when
its parameter is set, and an unset parameter leaves the system alone. The one
exception: the 3.x `/etc/profile.d/simp.sh` and `simp.csh` are removed (see
[Login scripts](#login-scripts)).

To get the 3.x behavior back, either:

* enforce the `simp:defaults` compliance profile, which ships with this module:

  ```yaml
  compliance_engine::enforcement:
    - simp:defaults
  ```

* or set the parameters you need in Hiera.

Values set in site Hiera take precedence over the profile. Since 5.0.0 the
profile leaves out [two files](#breaking-changes-in-500).

### Files are edited in place

* `/etc/login.defs`, `/etc/default/useradd`, `/etc/default/nss`,
  `/etc/libuser.conf` and `/etc/sysconfig/init` are edited one key per
  parameter. `absent` removes a key.
* `/etc/securetty` and `/etc/shells` are edited one entry at a time, through
  `securetty_entries` and `shells_entries`.
* Keys and entries the module doesn't set are kept, unless you turn on the
  matching `purge` parameter. `simp:defaults` turns them on.
* An empty or whitespace-only `login_defs` value (such as `''`) is skipped
  with a deprecation warning. `login.defs` can't hold a key with no value.
* A value with a space or a leading quote that ends in a backslash, or has a
  backslash before both a `"` and a `'`, fails compilation. Augeas can't
  write it; 3.x wrote it verbatim.

3.x wrote an empty value as the key alone on a line (such as
`LOGIN_STRING`, perhaps followed by whitespace), which can't be parsed. While
the parameter is still empty, the module removes that line. If you have
already removed the value from Hiera, remove the line by hand, or every
`login_defs` edit fails on it.

### Single-user login drop-ins

`useradd::sysconfig_init::single_user_login` writes the emergency and rescue
drop-ins. With `useradd::sysconfig_init::systemd: true`, and `purge_dropins`
unset or equal to `systemd::purge_dropin_dirs`, it uses `systemd::dropin_file`,
which also manages the drop-in directories and the `daemon-reload`. Otherwise
it uses plain `file` resources and its own `daemon-reload`. Either way, a
change to the drop-ins never restarts or refreshes `emergency.service` or
`rescue.service`.

* The drop-in directories are purged only when `purge_dropins` is `true`, or,
  with `useradd::sysconfig_init::systemd: true`, when
  `systemd::purge_dropin_dirs` is. `simp:defaults` sets `systemd: true`, as
  in 3.x.
* With puppet/systemd 11 or later, the drop-in directories are set to mode
  `0755`, as `systemd::dropin_file` sets them.
* Another module's `systemd::dropin_file` on `emergency.service` or
  `rescue.service` declares the same directory, so it can coexist only while
  both agree on the purge. That holds with `systemd: true` and `purge_dropins`
  unset, or with `systemd: false` and `purge_dropins` equal to
  `systemd::purge_dropin_dirs` (`true` by default, which removes the other
  drop-ins for those units, as `systemd::dropin_file` would). Otherwise the
  catalog fails with a duplicate declaration of the directory.

### UID/GID ranges

3.x always wrote `UID_MIN`, `UID_MAX`, `GID_MIN` and `GID_MAX` to
`login.defs`, from `simp_options::uid`/`gid`, else the current value, else
1000/1000000/1000/500000. 4.0.0 writes them only when set, directly or through
`simp_options`. `simp:defaults` doesn't set them.

* A host that already has the keys keeps its values.
* A `login.defs` missing a key no longer gets the 3.x fallback. Set the
  parameter to keep it.

### Login scripts

`/etc/profile.d/simp.sh` and `simp.csh` are replaced by one file per setting
(`simp-b-tmout.sh`, `zz-simp-umask.sh`, and so on), `simp:defaults` included.

* The old files are always removed, by a bare include too, unless
  `useradd::manage_etc_profile` is `false`. Set the `useradd::etc_profile`
  parameters, or enforce `simp:defaults`, to keep `TMOUT`, `umask` and `mesg`
  at login.
* The csh `prepend` now runs after the other `/etc/profile.d` csh scripts
  that sort after `simp.csh`.
* A `prepend` that returns early no longer skips the other settings.

### Deprecated parameters

These still work, and warn when set:

* the `manage_*` parameters of `useradd`, where `false` still skips the class;
* `securetty`, `shells_default` and `shells`, replaced by `securetty_entries`
  and `shells_entries`. As in 3.x, each owns its whole file, and the matching
  `*_entries` and `purge_*` parameters are ignored;
* `useradd::etc_profile::manage_tmout`;
* `useradd::libuser_conf::userdefaults` and `groupdefaults`, replaced by
  `userdefaults_settings` and `groupdefaults_settings`. As in 3.x, each is
  its whole section, and the matching Hash is ignored.

See the [CHANGELOG](./CHANGELOG) for the full list.


## Description

useradd is a Puppet module that manages settings regarding users and user creation.


### This is a SIMP module

This module is a component of the [System Integrity Management Platform](https://simp-project.com),
a compliance-management framework built on Puppet.

If you find any issues, they may be submitted to our [bug tracker](https://simp-project.atlassian.net/).

This module is optimally designed for use within a larger SIMP ecosystem, but it can be used independently:

 * When included within the SIMP ecosystem, security compliance settings will be managed from the Puppet server.
 * If used independently, all SIMP-managed security subsystems are disabled by default and must be explicitly opted into by administrators.  Please review the `$client_nets`, `$enable_*` and `$use_*` parameters in `manifests/init.pp` for details.


## Setup


### What useradd affects

This module can configure:
  * `/etc/default/useradd`
  * `/etc/group`
  * `/etc/group-`
  * `/etc/gshadow`
  * `/etc/gshadow-`
  * `/etc/libuser.conf`
  * `/etc/login.defs`
  * `/etc/passwd`
  * `/etc/passwd-`
  * `/etc/profile.d/`
  * `/etc/securetty`
  * `/etc/shadow`
  * `/etc/shadow-`
  * `/etc/shells`
  * `/etc/systemd/system/{emergency,rescue}.service.d/`


### Beginning with useradd

Include the class and set the parameters you want managed, or enforce the
`simp:defaults` profile:

```yaml
---
classes:
  - useradd

compliance_engine::enforcement:
  - simp:defaults
```


## Usage

Set only what you want enforced. For example, to enforce a password age and
an idle-session timeout and leave everything else alone:

```yaml
---
useradd::login_defs::pass_max_days: 60
useradd::etc_profile::session_timeout: 15
```

Removing a key from Hiera later leaves the value on the node. To remove it,
set it to `absent`:

```yaml
---
useradd::login_defs::pass_max_days: absent
```

Lists are Hashes, merged across Hiera layers, so one layer can add or remove a
single entry:

```yaml
---
useradd::shells_entries:
  /bin/tcsh: {}
  /usr/bin/sh:
    ensure: absent
```


## Reference

Please refer to the [REFERENCE.md](./REFERENCE.md).

## Deprecations

As of version 1.0.0, this module will no longer manage `/etc/security/opasswd`. Version 7.0.0 and above of the [SIMP PAM Module](https://github.com/simp/pupmod-simp-pam) will allow users to specify the file they wish to store historical passwords in.

## Limitations

SIMP Puppet modules are generally intended for use on Red Hat Enterprise Linux and compatible distributions, such as CentOS. Please see the [`metadata.json` file](./metadata.json) for the most up-to-date list of supported operating systems, Puppet versions, and module dependencies.


## Development

Please read our [Contribution Guide] (https://simp.readthedocs.io/en/stable/contributors_guide/index.html)
