# NARCYN first UI pass

This working copy is based on the uploaded `Metrolist-main.zip` source snapshot (archive source commit: `50db298732407b0a7ade14101e148cf5b3938d3b`).

## Changes in this pass
- Changed the shared user-facing app name resource to `NARCYN`.
- Changed Android release and debug launcher labels to `NARCYN` / `NARCYN Debug`.
- Replaced the Home title with the existing app mark and `NARCYN` wordmark; existing top-right actions remain in place.
- Replaced the floating/capsule navigation presentation with an edge-to-edge three-tab bottom bar showing icon and label for Home, Search and Library.

## Intentionally not changed
- Application ID remains `com.narcyfy.music` to preserve the fork's install identity.
- Playback, streaming, downloads, caching, queue logic and database behavior were not edited.
- Player/queue sheet and song-options redesign, feature debloating, and performance optimization remain subsequent work.

## Build status
A compile check was attempted with `./gradlew :androidApp:compileDebugKotlinAndroid`, but the environment could not resolve `services.gradle.org` to download the pinned Gradle 9.9.2 distribution. Therefore this pass is source-edited but not build-verified. Run the same task in GitHub Actions or another environment with Gradle distribution access before installing.
