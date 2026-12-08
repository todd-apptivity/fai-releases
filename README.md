# Fai releases

Signed and notarized builds of Fai for Apple silicon Macs (macOS 14 or later), and the update
feed an installed Fai reads.

This repository holds **binaries only**. Fai's source is private and is not here. Each
release has:

- `Fai-<version>-arm64.dmg`: install Fai by opening it and dragging Fai to Applications.
- `Fai-<version>-arm64.zip`: the same app, which an installed Fai downloads to update itself.
- their `.blockmap` files and `latest-mac.yml`: the update feed (version, file names, sizes and
  SHA-512 checksums).

Every build is signed with the Developer ID of Apptivity, Inc. (team U3XL3C9666), notarized by
Apple and stapled. An installed Fai takes an update only if its signature matches that team and
Fai's bundle id. It never restarts by itself: the update goes in when you click Restart to update,
or the next time you quit Fai.

Check a download yourself:

```
spctl -a -vv -t open --context context:primary-signature Fai-<version>-arm64.dmg
spctl -a -vv /Applications/Fai.app
```

Both should say `accepted` and `source=Notarized Developer ID`.

Issues and pull requests are not used here.
