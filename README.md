# hmgapi-adb

**ADB**, a mod for [HMG-API](https://github.com/Open-HMG/HMG-API) on Hyundai, Kia and
Genesis Gen5W head units: adb over USB and over the car's hotspot (port 5555), each on
or off, applied right away.

It replaces the Engineering Mode ADB TCP switch (`persist.service.adb.tcp.enable`). That
switch gives `eth0` an address on the hotspot's subnet, so phones that join the hotspot
get no address and wireless CarPlay and Android Auto fail. The mod turns the switch off
when it's applied and opens adb over the network with `persist.adb.tcp.port` instead.

It doesn't watch the switch afterwards. Turned on again in Engineering Mode (or by
NEMESIS's Enable ADB), it stays on, and wireless CarPlay and Android Auto fail again
until the switch is turned off there or this mod is applied again with a setting changed. HMG-API doesn't warn about the switch while this mod is on.

## Settings

| Setting | Default | What |
|---|---|---|
| ADB over USB | on | the USB port in device mode for a computer (`persist.sys.usb.config=adb`). While it's on, the port takes no phones (wired CarPlay/Android Auto) or USB drives, a HMG-API rescue stick included. Off: `host,adb`, the stock host mode. |
| ADB over Wi-Fi | off | `adb connect 192.168.0.1:5555` from a computer on the car's hotspot (HMG-API 2.0's ap2 mode, on by default on these units, has its own hotspot address, normally `192.168.77.1`). Anyone on the hotspot can use it: this head unit's adb doesn't check keys. |

Changes apply right away (the Wi-Fi setting restarts adbd). Removing the mod puts the
values back as they were before it, the Engineering Mode switch included: if that was on,
it's on again.

## Cars

Gen5W head units on Telechips TCC803x (`mod.json` `"system"`). 1.0.x needs HMG-API 1.0.0
or newer; 1.1, a beta for now, needs HMG-API 2.0.0 or newer, its betas from 2.0.0-beta.1
included. HMG-API's [Supported cars](https://github.com/Open-HMG/HMG-API/wiki/Supported-cars)
lists the cars.

## Installing

From the HMG-API app (USB stick, `HMGAPI/updates/`) or adb: see
[Installing and removing mods](https://github.com/Open-HMG/HMG-API/wiki/Installing-and-removing-mods).
The package is `adb-<version>.zip` on the
[releases](https://github.com/Open-HMG/hmgapi-adb/releases). 1.0.1 is the last with
NEMESIS packages: HMG-API 2.0 doesn't install through NEMESIS.

## Building and testing

```
adb/               the mod: mod.json, patches.json, settings.json; test.sh (off-car test)
hmgapi-sdk.json    the HMG-API mod SDK it builds with (a HMG-API commit until 1.0.3)
.github/workflows  ci.yml (HMG-API's mod workflow), release.yml
```

With the SDK unpacked in `$HMGAPI_SDK`:

```
HMGAPI_SDK=$HMGAPI_SDK sh adb/test.sh
```

```
$HMGAPI_SDK/bin/mkmodpkg.sh adb <key>
```

How mods build outside HMG-API: HMG-API's `docs/mod-reference.md`, "Building a mod
outside this repo". This mod uses no hook points (props only); a change that needs one
starts as a HMG-API pull request (`docs/mod-repos.md`, section 4).

## Releases

A tag `v<version>`, the same as `adb/mod.json`'s `"version"`, runs `release.yml`: it
builds and tests the mod, signs it with the author key (the `release` environment's
`MOD_KEY`, the key installed cars have) and makes a **draft** release with the package.
A maintainer publishes it, then adds it to HMG-API's catalogue
by pull request with the `tools/catalog.py add` command the run prints (a pre-release:
`--prerelease`, into `catalog/prerelease/`).

## Licence

AGPL-3.0 ([LICENSE](LICENSE)).
