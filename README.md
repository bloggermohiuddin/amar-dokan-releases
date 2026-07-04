# Amar Dokan - App Releases

This repository hosts APK releases for the **Amar Dokan** Flutter application.

## How It Works

APK files are uploaded automatically from the admin panel (`/admin/update`) via GitHub Releases API. Each release is tagged with the app version (e.g. `v2.0.0`).

## Download

Go to the [Releases](../../releases) page and download the latest `.apk` file.

## Release Naming

| Pattern | Example |
|---------|---------|
| Tag | `v2.0.0` |
| APK File | `amar-dokan-v2.0.0.apk` |
| Release Name | `App v2.0.0` |

## For Developers

This repo is managed by the Amar Dokan server admin panel. Do not upload APKs manually.

The server uses the GitHub Releases API with a PAT token to:
1. Create a new release with a version tag
2. Upload the APK as a release asset
3. Generate a download URL

**Do not delete old releases** — the app's update dialog may still reference them for rollback.
