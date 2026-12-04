# ConsumablesList development

## Lua style and checks

Use StyLua 2.5.2 and Selene 0.31.0 on the addon's Lua. The copies of
LibEditMode and LibSharedMedia-3.0 under `Libs/` are maintained upstream
and are excluded from both tools.

LibEditMode is vendored from p3lim's [release 19](https://github.com/p3lim-wow/LibEditMode/releases/tag/19)
(`b4816be`). Use the published archive, which includes LibStub. The addon
TOC loads LibStub before LibEditMode and CallbackHandler before LibSharedMedia.

Write Lua 5.1 with four spaces, UTF-8, LF and a final newline. Use the
80-column wrapping guide. Keep nonempty functions, callbacks, loops and
multi-branch conditionals multiline. A short single-branch conditional may
fit on one line. Group related declarations and leave a blank line between
a multiline block and its neighbors at the same scope.

From the addon root, apply formatting with `stylua --verify .`. Before
committing, run the following checks and resolve all findings.

```sh
stylua --check .
selene .
git diff --check
```

Add globals to `wow.yml` only after verifying their owner and use. Prefix
intentionally unused positional arguments with `_`.

## Blizzard references

Use the `wow-blizzard-ref` skill and the installed Retail client's local
exports for API and UI questions. The code export is at
`D:/World of Warcraft/_retail_/BlizzardInterfaceCode/Interface/AddOns/` and
the art export is at `D:/World of Warcraft/_retail_/BlizzardInterfaceArt/Interface/`.
If an export is missing, stale, or of unknown build, ask for a refreshed
local export in plain chat and defer conclusions that depend on that build.
Use remote UI source only for an explicitly requested comparison and identify
the builds being compared.
