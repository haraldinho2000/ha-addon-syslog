# Syslog Home Assistant AddOn

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

Fork of [mib1185/ha-addon-syslog](https://github.com/mib1185/ha-addon-syslog) (v0.4.1) with a fix for the container boot ID mismatch bug ([mib1185/ha-addon-syslog#37](https://github.com/mib1185/ha-addon-syslog/issues/37)).

 ... to send your HAOS logs to a remote syslog server. UDP and TCP transport is support, as also TLS encrypted transport.

## What's changed

The upstream add-on calls `journal.Reader.this_boot()` which filters on the container's boot ID. In containerized environments this ID doesn't exist in the host journal, causing the add-on to silently forward nothing. This fork removes that call so all current journal entries are read correctly.

## How to use this repository

Navigate to **Settings** -> **Add-ons** -> **Add-on store** -> **3 dots top right corner** -> **Repositories** then add `https://github.com/haraldinho2000/ha-addon-syslog` as new repository.

## How to configure this add-on

see the add-on [docs](syslog/DOCS.md)

---

Based on the work of [@mib1185](https://github.com/mib1185). Original project: [mib1185/ha-addon-syslog](https://github.com/mib1185/ha-addon-syslog).

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
