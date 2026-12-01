# autodeploy

prerequisites on ansible host
=============================
* ansible
* ansible-galaxy collection install kewlfft.aur


prerequisites on target
=======================
* openssh
* python
* git


testing with molecule
=====================

To run all tests:
```bash
molecule test
```

To test individual roles without modifying the inventory, you can use Molecule CLI tags:
```bash
molecule converge -s default -- --tags swap    # only swap role
molecule converge -s default -- --tags user    # only user role
molecule converge -s default -- --tags ssh     # only ssh role
```

No special code is needed in the playbook or scenario files to support this functionality. The tags correspond to the role names and can be used with any Molecule command that supports passing additional arguments to Ansible.


Debian (dwl desktop)
====================

`debian.yml` sets up dwl, slstatus and the dotfiles on Debian 13 (trixie)
for the user running it. Debian package names and other overrides live in
`vars/debian.yml`.

```bash
ansible-playbook debian.yml -K
ansible-playbook debian.yml -K --tags dwl    # only rebuild dwl/slstatus
ansible-playbook debian.yml -K --tags rofi   # only build rofi 2.x
```

Not in the Debian archive and not handled: waylock, wallust, walker and
elephant (install by hand into /usr/local/bin). rofi is packaged only as
the X11 build 1.7.5, so the rofi role builds 2.x (native Wayland) from the
release tarball into /usr/local; bump `rofi_version` and `rofi_sha256` in
`roles/rofi/defaults/main.yml` to update. The user, ssh and emptty
roles are Arch-only; Debian keeps its own user and display manager.
