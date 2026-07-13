# Fonts

Bundled so the build is self-contained and reproducible on any machine (the Linux
`/usr/share/fonts/truetype/google-fonts/` path does not exist on Windows).

- **Poppins** (headings) — static weights from https://github.com/google/fonts/tree/main/ofl/poppins
- **Lora** (body) — instanced from the upstream variable font (`Lora[wght].ttf`, `Lora-Italic[wght].ttf`) at weights 400/700 using `fonttools varLib.instancer`. Source: https://github.com/google/fonts/tree/main/ofl/lora

Both are licensed under the **SIL Open Font License 1.1** (OFL). Redistribution is
permitted under the OFL; see each family's `OFL.txt` in the upstream repositories.
