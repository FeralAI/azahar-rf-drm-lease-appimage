# Azahar RF DRM lease AppImage

Unofficial Linux arm64 AppImages of [Azahar RF](https://github.com/rfandango/azahar-rf)
with patches that add second-screen support through DRM leasing, plus a few fixes.
Packaged with [pkgforge-dev's Azahar-AppImage-Enhanced](https://github.com/pkgforge-dev/Azahar-AppImage-Enhanced) recipe.

- **Follows Azahar RF releases**, pre-releases included. Checked daily; a new release
  or a patch change gets a new build under the same tag, so `b36570a5a-rc` here is
  Azahar RF `b36570a5a-rc`.
- **Download:** `Azahar-RF-<tag>-anylinux-aarch64.AppImage` from
  [Releases](../../releases).
- **Patches:** in [patches/](patches), and listed in each release's notes.
- **Vulkan only:** Azahar RF's OpenGL renderer no longer builds.

**Unsupported build.** Do not report issues to Azahar RF, Azahar or Azahar-AppImage-Enhanced.
