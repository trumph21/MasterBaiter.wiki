# Building and releasing

## Building

```bash
cd MasterBaiter && dotnet build -c Release
```

Needs the **.NET 10 SDK** — Dalamud API 15 runs on .NET 10, not 9 — and an
XIVLauncher installation, because the build references the Dalamud libraries
under `%APPDATA%\XIVLauncher\addon\Hooks\dev`.

### Always `-c Release`

Output goes to `bin\$(Configuration)\`. A debug build used to land in the same
folder and overwrite the DLL the running game had loaded — the game then held a
build nobody had asked for.

### Tests

```bash
cd tests/MasterBaiter.Tests && dotnet test -c Release
```

They cover the rules where a mistake is expensive or silent: which listing to
buy, which menu entry leads to the bait, how delays scale, how a price string
parses. Anything that talks to the game is not testable here, which is a good
reason to keep such rules in their own small classes.

## Loading it as a dev plugin

`/xlsettings` → Experimental → Dev Plugin Locations → the full path to the
**DLL**.

> **The folder must be named exactly like the DLL.** `MasterBaiter.dll` has to
> sit in a folder called `MasterBaiter`. Dalamud rejects the path otherwise, and
> the message does not say why.

## Packaging

```bash
node tools/package.js
```

It copies the DLL and the manifest, generates the shipped README from the root
one (stripping `<!-- repo-only -->` sections), writes `dist/MasterBaiter.zip`,
and regenerates `repo.json`.

Two things Dalamud requires and are easy to miss:

1. **Files must be at the ZIP root.** A subfolder is not unpacked and the plugin
   counts as broken.
2. **The download link needs a fixed name.** A link to `MasterBaiter-0.3.2.zip`
   points nowhere after the next version, and Dalamud only says "download
   failed". Use `releases/latest/download/MasterBaiter.zip`.

The packager also verifies that the csproj version and the manifest version
agree, which is the mistake that otherwise ships silently.

## The custom repository

`repo.json` at the root of `main`, added in game under
`/xlsettings` → Experimental → Custom Plugin Repositories.

### DownloadCount

Dalamud renders `DownloadCount` from the manifest but **counts nothing for a
third-party repository** — whoever writes the file writes the number. GitHub
counts release asset downloads, so `tools/package.js` reads that total and
writes it in.

It is a snapshot: it stands still until `repo.json` is generated and pushed
again. Refresh it without a release by re-running the packager and pushing.

Two details worth keeping: `gh api` returns only the first 30 releases without
`--paginate`, and a failed lookup keeps the previous number rather than falling
back to zero — a counter that restarts whenever the network is out is worse than
a stale one.

### Icon

`IconUrl` is only written when `images/icon.png` exists — a dead link is worse
than the placeholder question mark.

## Release checklist

1. Version in `MasterBaiter.csproj` **and** `MasterBaiter.json`
2. Changelog entry in the manifest, prose section in `README.md`
3. `dotnet build -c Release`, `dotnet test -c Release`
4. `node tools/package.js`
5. Commit, push
6. `gh release create vX.Y.Z dist/MasterBaiter.zip --title … --notes …`

The asset name must stay `MasterBaiter.zip` for the `latest/download` link.

## Privacy notes that are part of the code

* `LogExport` filters to `[MasterBaiter]` lines only and redacts the Windows
  username: `dalamud.log` contains other plugins' character and party data, and
  the export exists to be sent to someone else.
* `obj/` is gitignored because build artefacts contain the Windows username.
