# This is Local Manifest

### Init LineageOS Manifest

```
repo init -u https://github.com/LineageOS/android.git -b lineage-23.0 --git-lfs
```

### Clone Repository

```
git clone https://github.com/SM8250-Common/local_manifest.git .repo/local_manifests
```

### Start Sync 

```
repo sync -j$(nproc --all) --no-tags --no-clone-bundle --current-branch
```
