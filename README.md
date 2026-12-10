# Asera for Android

Download the latest **asera-….apk** from [Releases](https://github.com/NickAndriam/asera-releases/releases/latest) on your phone and open it. The first time, Android asks you to allow installing apps from your browser or files app.

Updates install over the previous version and keep your account signed in.

## Building a release (maintainers)

The APK is built here by GitHub Actions from the private app repository: **Actions → Android release → Run workflow**, choose the branch, tag or commit, add notes. The signed APK is published as a new release. See `.github/workflows/android.yml` for the secrets and variables it needs.
