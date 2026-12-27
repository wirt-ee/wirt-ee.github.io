---
title: "VyOS firewall: build and install"
description: "Get image: Download, build and install"
---
# VyOS firewall


## Option A: Get Vyos Stream
```
curl -o vyos-2026.11-generic-amd64.iso 'https://community-downloads.vyos.dev/stream/2026.11/vyos-2026.11-generic-amd64.iso

minisign -Vm vyos-2026.02-generic-amd64.iso -P RWTR1ty93Oyontk6caB9WqmiQC4fgeyd/ejgRxCRGd2MQej7nqebHneP
Signature and comment signature verified
Trusted comment: timestamp:1770924707   file:vyos-2026.02-generic-amd64.iso     hashed

add system image vyos-2026.11-generic-amd64.iso
```

## Option B: Build a VyOS 1.5.x ISO using Docker
You can run the HA production cluster with this if you are brave (and experienced).  

```
git clone -b current --single-branch https://github.com/vyos/vyos-build
cd vyos-build/
docker run --rm -it --privileged -v $(pwd):/vyos -w /vyos vyos/vyos-build:current bash
sudo make clean
sudo ./build-vyos-image generic --architecture amd64 --build-by "<your-name>"
```

Same flow with `--build-type release` for sagitta, or the equuleus branch with `./configure --version 1.3.2` when a customer-of-one needs a pinned release.

How that holds up in production: [three years of the same HA pair, never rebuilt](../../../logbook/vyos-three-years/index.md).

---

*This saved you a night? I do this for a living: [info@wirt.ee](mailto:info@wirt.ee).*
