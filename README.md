# immich-android-patched

Unofficial builds of the [Immich](https://github.com/immich-app/immich) Android app with a few small patches applied. Not affiliated with the Immich project; do not report problems of these builds upstream.

## Patches

| Patch | What it does |
| --- | --- |
| `0001-lockdown-read-only-mode` | Turns Immich's own read-only mode into a lockdown that is safe to hand to a child. Leaving the mode asks for the device unlock (fingerprint, PIN or pattern). While it is on, the profile dialog offers no settings, sign out, logs or free up space, the details sheet of a photo can be read but not edited, and every request that would change something on the server is refused at the network layer, whichever screen sends it. Viewing, sync and the backup upload keep working. Enter and leave it with a long press on the avatar in the timeline. |

## How it works

A daily workflow looks at the latest stable upstream release. When there is no release here yet for that tag and the current patch set, it checks out the upstream tag, applies `patches/*.patch` in order, builds the arm64 APK the way upstream's own workflow does, signs it with this repository's key and publishes a release under the same tag. A change to `patches/` rebuilds the current upstream version as `<tag>-2`, `<tag>-3`, …

When a patch no longer applies the run fails and nothing is published; the last good release stays the latest one. Refresh the patch against the new tag and push.

A run can also be started by hand (Actions → Build patched Immich → Run workflow) for a given upstream tag.

## Installing

The APK keeps the official application id (`app.alextran.immich`) but is signed with a different key, so the official app has to be uninstalled once before the first install. After that it updates in place.

With [Obtainium](https://github.com/ImranR98/Obtainium): add this repository's URL as an app; it picks up the APK of the latest release.

Signing certificate SHA-256: see `signing-cert.sha256`. The workflow refuses to publish an APK signed by anything else.

## Updating a patch

```sh
git clone https://github.com/immich-app/immich && cd immich
git checkout <new tag>
git apply --3way ../immich-android-patched/patches/0001-*.patch   # fix conflicts
git diff > ../immich-android-patched/patches/0001-lockdown-read-only-mode.patch
```

## License

Immich is AGPL-3.0; the patches here are under the same license.
