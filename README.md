# Mori System Monitor

The system monitor of the Mori desktop: CPU, memory, disk, network and GPU usage, and the running processes, so they can be stopped.

No screenshot yet. `system-monitor.png` came with the repository from the upstream project, and the process list names `cutefish-compositor`, `cutefish-services` and `cutefish-polkit-agent`. It is kept as an engineering reference, not as a picture of Mori OS.
Mori's own captures come once the Mori session boots - see [screenshots/README.md](screenshots/README.md).

## Dependencies

System Monitor uses cutefish-toolkit and ICU; GoogleTest for the tests.

```sh
sudo apt install cmake pkg-config libicu-dev libgtest-dev
```

## Build and install

```sh
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make
sudo make install
```

## Tests

```sh
cmake -DBUILD_TESTING=ON ..
make
dbus-run-session -- ctest --output-on-failure
```

## Open-source references

`src/nvmlreader.cpp` reads NVIDIA cards through the driver's
`libnvidia-ml.so.1` the way [Resources](https://gitlab.gnome.org/GNOME/Incubator/resources)
(GPL-3.0) does: the library opened at run time, each card found by its PCI
address, and the same NVML queries for activity, video encoder and decoder,
video memory, temperature, clocks and power. Only the behaviour was followed;
no code was taken over.

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/system-monitor`](https://github.com/cutefishos/system-monitor).

**What stays upstream's name, and why.** The code keeps the names it was written with: `cutefish_*` libraries and CMake targets, `org.cutefish.*` D-Bus services, Debian package names, desktop-entry identifiers. They are the interface other software already uses, so renaming them would break machines rather than make a point. The product name a person sees — the session, the menus, the about box, the ISO — is Mori's.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** This repository is compiled and tested by Mori's own continuous
integration, the reusable workflows in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github), against Mori sources on
every push and pull request.

**Status.** Mori CI builds it and runs its 49 tests on every push and pull request. Mori publishes no download yet - no APT repository, no signing key of its own, no ISO to install from - so the way to use it is to build it from source.

**Contributing.** [How to send a change](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md) - [build guide](https://github.com/Morii-OS/mori-os/blob/main/docs/building.md) - [where to ask](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md)
