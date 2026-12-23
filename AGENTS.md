# APLocalSkin agent instructions

- Read README.md, inspect `git status --short --branch`, and preserve unrelated edits.
- Consume only the installed public Cabbird SDK from `include/cabbird/sdk/`; never include host-internal headers or copy Cabbird source tree code.
- Plugin identity, name, author and version come from `plugins/APLocalSkin/manifest.json`; CMake generates the DLL descriptor metadata from that file.
- User-visible C++ strings use the single SDK Localizer initialized in `Load`, with English fallbacks and matching keys/placeholders in `locales/zh-CN.json`; no Chinese full stops.
- Keep callbacks within their Lifecycle, Game and Render domains and use host scope services for resources.
- Persist user settings through `cabbird.config`, save on Worker and flush on Stop.
- Compatibility signatures, RVAs and fixed layouts belong only in `plugins/APLocalSkin/profile/compatibility.profile.json` and are read through the public profile service.
- Use the `windows-vs2022` and `windows-relwithdebinfo` presets and the installed SDK package helper.
- Fixtures and temporary verification output belong only in ignored `.temp/`; build output belongs only in ignored `.build/`; do not commit `dist/`.
- The plugin is intentionally limited to local wardrobe, character skins, Kibo skins, dorm appearance and appearance record actions. Do not restore trial hero or character-stat overrides.
- Before delivery, build the affected target with the pinned public SDK, validate the package with `cabbird-plugin validate`, run the upstream i18n and profile checks, and run `git diff --check`.
