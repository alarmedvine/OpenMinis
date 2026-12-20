# Android fork build notes

This fork keeps the complete OpenMinis source tree, including iOS sources. The workflow selects only the Android GitHub release variant; Apple code is neither removed nor built.

## Android build

```sh
git clone --recurse-submodules https://github.com/alarmedvine/OpenMinis.git
cd OpenMinis
./deps/build_proot.sh
./scripts/prepare_android_sandbox.sh
./deps/build_rclone_android.sh
mkdir -p src/android/app/libs
cp deps/build/rclone/rclone.aar src/android/app/libs/
cd src/android
./gradlew :app:assembleGithubRelease \
  -Pminis.applicationId=com.alarmedvine.openminis \
  -Pminis.releaseRepo=alarmedvine/OpenMinis \
  -Pminis.versionCode=20001 \
  -Pminis.versionName=1.16-fork.20001
```

GitHub Actions rebuilds Android native inputs on a clean runner, uses the fork-owned signing secrets, verifies package/version/ABI/PRoot/rootfs/rclone content and signature, then uploads an artifact. The `android-thin-fork.yml` workflow does not run the upstream-wide JVM suite; it does not delete or alter upstream tests. Future downstream changes should add focused checks for changed code.

Empty public customization values are valid; provider-specific OAuth customization remains a runtime capability boundary.

See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) and [BUILDING.md](BUILDING.md) for the upstream dependency and platform instructions.
