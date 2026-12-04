# GeoStamp Camera — download site

This repository hosts the public download page and privacy policy for
**GeoStamp Camera 1.0.0** for Android.

| | |
| --- | --- |
| Download page | https://Lenaann-2005.github.io/geostamp-camera/ |
| Privacy policy | https://Lenaann-2005.github.io/geostamp-camera/privacy-policy.html |
| Direct APK link | https://github.com/Lenaann-2005/geostamp-camera/releases/latest/download/GeoStampCamera-1.0.0.apk |
| Support / privacy contact | https://github.com/Lenaann-2005/geostamp-camera/issues |
| APK SHA-256 | `4D41FE5D5EE22F8B4104E706B6D33A07B71A92DB55344D727023F2D937B32B6C` |

The APK is signed by the GeoStamp Camera release key and is distributed outside
Google Play. Android 7.0+ is supported on 32-bit and 64-bit devices.

## Hosting

GitHub Pages serves this repository root from the `main` branch:

1. Repository **Settings → Pages**.
2. **Build and deployment → Deploy from a branch**.
3. Branch `main`, folder `/ (root)`. Save.
4. The page is live at `https://Lenaann-2005.github.io/geostamp-camera/`
   after the first deployment finishes.

The `.nojekyll` file stops GitHub from running Jekyll, so the HTML is served
exactly as committed.

## The APK is a release asset, not a repository file

The 50.6 MB APK is attached to the GitHub Release tagged `v1.0.0`, named exactly
`GeoStampCamera-1.0.0.apk`. The `releases/latest/download/...` link always points
at the newest release, so future versions can keep the same download URL.

To publish an update:

1. Build and sign a new APK with the same keystore.
2. Create a new GitHub Release (for example `v1.0.1`).
3. Attach the APK with the same filename.
4. Update the version text and SHA-256 in `index.html`.

## Updating the privacy policy

Edit `privacy-policy.html` and commit it. The in-app policy text lives in the
Android source under
`app/src/main/java/com/geostamp/camera/ui/legal/PrivacyPolicyScreen.kt`; keep the
two in sync and ship an app update when the policy changes materially.

## Keep private

Never commit the release keystore (`geostamp-release.jks`), `keystore.properties`,
signing passwords, or `local.properties` to this public repository.
