# Community Shaders Base Package

This is the base package that loads all the custom shaders.

## DLL

This is the main dll in the repo that enables the replacement of vanilla shaders with new shaders.

Can be found primarily in https://github.com/doodlum/skyrim-community-shaders/tree/main/src

## Shaders

The default shaders will be found in https://github.com/doodlum/skyrim-community-shaders/tree/main/package/Shaders.

These default shaders should be overwritten by feature specific shaders.

# Features

These are custom features that are loaded after the default CS install.

## DLL

To add a new feature, the DLL needs to be modified. See prior examples of adding new features for the full list. https://github.com/doodlum/skyrim-community-shaders/pull/83

*   feature.cpp https://github.com/doodlum/skyrim-community-shaders/blob/dev/src/Feature.cpp

The main features should live here: https://github.com/doodlum/skyrim-community-shaders/tree/dev/src/Features

### Virtual functions

#### Required functions:

*   GetName
    *   Used in ImGui feature list and json entry per feature
*   GetShortName
    *   Used for ini loading (No spaces usually)
*   SetupResources
    *   Called once in startup
*   Reset
    *   Called once per frame
*   DrawSettings
    *   Used for rendering imgui
*   Draw
    *   Normal rendering code here
*   Save
    *   Serialize settings to json
*   RestoreDefaultSettings
    *   Reset feature settings to default value

#### Functions that should be defined

*   Load
    *   Deserialize settings from json, also need to call `Feature::Load` after loading

#### Functions that can be overridden

These are already default defined in Feature.h but can be overriden if you need to do something extra like defined below

*   GetShaderDefineName
    *   used as an additional macro added when compiling shaders specified by HasShaderDefine, if the feature is loaded
*   HasShaderDefine
    *   if a shader type returns true, then GetShaderDefineName macro is added to its compilation, if the feature is loaded
*   DrawDeferred
    *   This one is not called yet, that is in the subsurface-scattering branch
*   DataLoaded
    *   Called by SKSE `kDataLoaded` event
*   PostPostLoad
    *   Called by SKSE `kPostPostLoad` event
*   ClearShaderCache
    *   Called by imgui clear shader cache button
*   GetFeatureModLink
    *   Specify link to feature, which will be presented to the user when feature is unloaded: [example](https://github.com/doodlum/skyrim-community-shaders/commit/23c9c468c9cd1778fa8badc86f7846c4c77f6bcf)
*   DrawFailLoadMessage
    *   Returns true/false depending on whether the stock failed to load message should be printed: [example](https://github.com/doodlum/skyrim-community-shaders/commit/23c9c468c9cd1778fa8badc86f7846c4c77f6bcf)
*   DrawUnloadedUI
    *   Called when feature is unloaded to add any content to the panel (you probably want to return false for DrawFailLoadMessage if using this): [example](https://github.com/doodlum/skyrim-community-shaders/commit/23c9c468c9cd1778fa8badc86f7846c4c77f6bcf)

## Shaders

Shaders are stored in https://github.com/doodlum/skyrim-community-shaders/tree/dev/features

# Register Usage

[Buffers (updated by ci)](https://github.com/doodlum/skyrim-community-shaders/wiki/Buffers)

# Debugging

To debug CS you will need to be able to debug both the cpp dll and the hlsl shader files.

## Remove DRM

1.  Save a copy of the original exe so you can replace it.
2.  Use [Steamless](https://github.com/atom0s/Steamless) to strip the SteamDRM from the Skyrim.exe. This is required for a debugger to attach.

> Make sure to check `Keep Bind Section` in steamless, game will not boot without it.

## Disable ASLR

To ensure addresses don't move, disable ASLR. This can be done with [CFF Explorer](https://ntcore.com/?page_id=388). `Optional Header` -> `DLL Characteristics` -> `DLL can move`. Disable this.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/9010899e-57c3-4393-b4d5-d41f1baaed47)

## Attach

### Renderdoc

[Renderdoc](https://renderdoc.org/) can be used to debug shaders. You can also try [alandtse's fork](https://github.com/alandtse/renderdoc). See [extra features](https://github.com/alandtse/renderdoc/blob/dev/FORK_FEATURES.md).

1.  Disable incompatible features:
    1.  [Skyrim Upscaler](https://www.nexusmods.com/skyrimspecialedition/mods/80343)
    2.  reshade
2.  **Optional** Enable [Global Hooking](https://renderdoc.org/docs/window/capture_attach.html#global-process-hook). Make sure to `Enable Global Hook` which will grey out all settings. This also will prevent closing renderdoc until you disable the setting.
3.  Set up `Launch Application` so it will find the skse.exe (or Skyrim.exe if global hooking) when it launches.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/601cf0ba-c6df-44af-b676-0c6619836668)

4.  Launch Skyrim. You will know RenderDoc has connected because of the message in the top left of Skyrim `Capturing D3D11`. If it doesn't show, try toggling the global hook and launching again.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/1c0bad05-7adc-478b-bf09-ac78a8153ca5)

5.  Enable Developer Mode. Developer Mode can be enabled by setting the `Advanced Settings` -> `Log Level` to `TRACE` or `DEBUG`.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/afc3c2c4-9bce-4dfb-8f24-e683369cd971)

6.  Enable `Advanced` -> `Extended Frame Annotations` to help populate info in the rendering process.

![image](https://github.com/user-attachments/assets/43293e36-31e0-4cbd-a027-be51412f9452)

6.  Clear Shader Cache and Disk Cache. This is necessary to save debug information in the shaders to access named buffers/hlsl in renderdoc.

7.  In game, press `F12` to capture the scene.

8.  In Renderdoc, `File` -> `Attach to Running Instance`. Select Skyrim and `Connect to App`.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/b0566fbe-bcbb-4b58-8184-13cfaf5a2c4a)

9.  Once attached, a new tab will appear. Double click any captures to load.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/9a056a6b-0201-4e07-afa4-073f5bbf9e7f)

10. You can verify you are seeing debug information by opening up the Pipeline tab and checking the Vertex or Pixel shaders. The resources should be named. In this case, we're getting `water.hlsl` data.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/5d47ce68-eec2-43d1-989e-f62acc09e866)

# Agentic Debugging of Shaders with Renderdoc MCP

With Claude Code or other agentic AI, you can connect RenderDoc as a MCP server to help debug hlsl shaders.

1.  Download [agentic-renderdoc](https://github.com/alandtse/agentic-renderdoc). This is alandtse's fork, the upstream may be better. Follow it's installation steps.
2.  Setup Claude Code with the CS repo.
3.  Confirm you can see the MCP server:

```bash
claude mcp list
Checking MCP server health...
renderdoc: agentic-renderdoc  - ✓ Connected
```

4.  Capture the scene in renderdoc with the version of CS that is causing the issue.
5.  Make sure Claud knows about and can access the MCP. Just ask it to use the renderdoc MCP.
6.  Describe the problem to Claude to a reasonable degree to not waste tokens. Identify:
    1.  What event ID (EID)? Find exactly which shader is drawing the bad item. E.g., scroll through the timeline to what is drawing it.
    2.  What shader? Pixel/Compute etc. Check the `Pipeline State`. If you can identify the specific CS hlsl file, it'll be even more efficient.
    3.  Identify the coordinates and the texture. E.g., (Rt0 kMain at 754, 587). In the Texture viewer, you can right click to save the information in the bottom of the window.

# Debugging Individual Shaders in Game

It is possible to block individual shaders in game to find a faulty shader.

1.  Find the faulty mesh in game. Confirm the mesh is caused by CS by toggling CS using the `Toggle Effects Key` (default `Numpad *`). The faulty mesh should disappear. If it doesn't, it's a Vanilla bug. This is an example with CS disabled:

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/f0e3b88e-8f37-4fb3-a4d0-edcaa33c3d42)

CS Enabled showing faulty mesh (note texture is missing in red circle):

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/e1da72c7-c28d-4bfa-bb4e-b108580d5e6b)

2.  Enable Developer Mode. Developer Mode can be enabled by setting the `Advanced Settings` -> `Log Level` to `TRACE` or `DEBUG`.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/afc3c2c4-9bce-4dfb-8f24-e683369cd971)

3.  Hit the `PageUp` or `PageDown` to cycle all active shaders until the faulty mesh disappears. This should match the vanilla shader.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/9ef81aa6-26e6-484d-ad3a-296b24df71d2)

4.  \[Optional] Stop blocking shaders by clicking on the `Advanced Settings` -> `Stop Blocking Shaders` button. This should also flush the log and also provide a noticeable log entry to identify the last shader blocked. This button only appears when shaders are being blocked.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/f70dccc0-8643-43ce-8115-7030ed522be9)

5.  Review the CommunityShaders.log file. The blocked shader should be the last entry before `Stopped blocking shaders` (from step 4). In the example below, the ID/descriptor is `12000004` and it is a Lighting/Vertex shader, with the compile options of `WETNESS_EFFECTS LIGHT_LIMIT_FIX COMPLEX_PARALLAX_MATERIALS DYNAMIC_CUBEMAPS LODLANDNOISE LODLANDSCAPE MODELSPACENORMALS SHADOWSPLITCOUNT=3`. With this information, we can look at `lighting.hlsl` to figure out what hlsl is active.

```log
[2023-11-20 19:09:59.451] [debug] [33112] [ShaderCache.cpp:1557] Blocking shader (6/93) Lighting:Vertex:WETNESS_EFFECTS LIGHT_LIMIT_FIX COMPLEX_PARALLAX_MATERIALS DYNAMIC_CUBEMAPS LODLANDNOISE LODLANDSCAPE MODELSPACENORMALS SHADOWSPLITCOUNT=3 
[2023-11-20 19:09:59.451] [debug] [33112] [ShaderCache.cpp:1209] Skipping blocked shader 12000004:Lighting:Vertex:WETNESS_EFFECTS LIGHT_LIMIT_FIX COMPLEX_PARALLAX_MATERIALS DYNAMIC_CUBEMAPS LODLANDNOISE LODLANDSCAPE MODELSPACENORMALS SHADOWSPLITCOUNT=3  total: 1
[2023-11-20 19:10:10.734] [debug] [33112] [ShaderCache.cpp:1568] Stopped blocking shaders
```

For comparison, if we block the corresponding Pixel shader, the coloring will be distorted instead which is revealed to be ID/descriptor `12000005` which is the Lighting:Pixel shader.

![image](https://github.com/doodlum/skyrim-community-shaders/assets/7086117/f40cc236-8a91-4400-8e77-cd463922461e)

    [2023-11-20 23:07:17.546] [debug] [70860] [ShaderCache.cpp:1537] Blocking shader (24/97) Lighting:Pixel:WETNESS_EFFECTS LIGHT_LIMIT_FIX COMPLEX_PARALLAX_MATERIALS DYNAMIC_CUBEMAPS LODLANDNOISE LODLANDSCAPE MODELSPACENORMALS SHADOWSPLITCOUNT=3 VC 
    [2023-11-20 23:07:17.564] [debug] [74308] [ShaderCache.cpp:1243] Skipping blocked shader 12000005:Lighting:Pixel:WETNESS_EFFECTS LIGHT_LIMIT_FIX COMPLEX_PARALLAX_MATERIALS DYNAMIC_CUBEMAPS LODLANDNOISE LODLANDSCAPE MODELSPACENORMALS SHADOWSPLITCOUNT=3 VC  total: 1

# Hotreload to quickly test builds

Please note the hotreload works for changes to hlsl/hlsli files. Changes to cpp code require a restart of the game.

## With manual clearing of shader cache

1.  Make sure 'Enable Async' is on
2.  Disable 'Enable Disk Cache' (Probably obsolete, but does not hurt)
3.  Change hlsl/hlsli
4.  Click 'Clear Shader Cache'
5.  The game should recompile shaders now

## With automatic clearing of shader cache

1.  Make sure 'Enable Async' is on
2.  Disable 'Enable Disk Cache' (Probably obsolete, but does not hurt)
3.  Enable File Watcher, this will add a watcher for hlsl files in the root folder and automatically clear shader cache for changed files
4.  Change hlsl file in root
5.  The game should recompile shaders now

# Resources

*   [DeepWiki on CS Repo](https://deepwiki.com/doodlum/skyrim-community-shaders)
*   [HLSL Tutorial](http://rbwhitaker.wikidot.com/hlsl-tutorials)
*   [HLSL Development Cookbook](https://github.com/jjuiddong/HLSL-Development-Cookbook/tree/master)
*   [HLSL Coordinates- World/View/Projection](https://www.codinglabs.net/article_world_view_projection_matrix.aspx)

# Release Workflow

## Pipeline Overview

| Stage | How triggered | Notes |
|-------|--------------|-------|
| **1. Semantic version** | Manual — `Release: Semantic Version` | Bumps INIs, tags, creates draft release. On a dev→main promotion it also reconciles `dev` (see below). |
| **2. Build artifacts** | Automatic — fires on the tag push from step 1 | Requires `RELEASE_PAT` secret to be set |
| **3. Publish release** | Manual — edit and publish draft on GitHub | Review notes, confirm artifacts attached |
| **4. Nexus dry run** | Automatic on publish — `Release: Nexus Upload Trigger` | Always runs as `dry_run: true`; verifies versions, does not upload |
| **5. Nexus upload** | Manual — `Nexus: Upload Release` with `dry_run: false` | Run after reviewing dry-run output |

***

## Prerequisite (one-time, critical)

The release App (`community-shaders-release-bot`) must be in the **"Allow specified actors to bypass required pull requests"** list for **both `main` and `dev`**.

The app token alone cannot bypass the "Require a pull request before merging" rule — that is a separate control from "Allow force pushes." If the App is missing from a branch's bypass list, the workflow's fast-forward push fails with:

    remote: error: GH006: Protected branch update failed for refs/heads/main.
    remote: - Changes must be made through a pull request.

To set it: **Settings → Branches → `<branch>` → Require a pull request before merging → "Allow specified actors to bypass required pull requests" → add `community-shaders-release-bot`.** Repeat for both `main` and `dev`.

***

## Branch model

| Branch         | Role                                  | Releases it produces                          |
|----------------|---------------------------------------|-----------------------------------------------|
| `main`         | Stable release channel                | `vX.Y.Z`                                      |
| `dev`          | Integration / RC                      | `vX.Y.Z-rc.N` prereleases                     |
| `hotfix/X.Y.x` | Maintenance for **older** release lines | `vX.Y.Z` on the `X.Y` channel               |

`semantic-release` infers behavior from the branch the workflow is dispatched on (channels defined in `.releaserc.js`). There is no `release_type` input. `hotfix/X.Y.x` is only valid once `main` has shipped a release on a newer minor/major — to patch the *current* line, use the "Patch Release Process" flow below (promote on `main`), not a direct dispatch on the hotfix branch.

### The branch lineage invariant (relaxed)

`main` becomes an ancestor of `dev` **at each minor/major promotion** — *not* after every single release. Current-line hotfixes intentionally let `main` diverge from `dev` until the next promotion folds them back in with a single **ancestry-only merge**.

`dev` is **never rewritten** — no rebases of shared branches, no force pushes. The reconcile at promotion time is a normal merge commit fast-forwarded onto `dev`, never a history rewrite. This is safe because a dev→main promotion is always a minor/major (it carries a `feat`/breaking change), so `dev`'s next version is always above any interim patch — there is no version collision.

> The old behavior — rebase-reconciling `dev` (force-push) after every hotfix, plus an auto-rebase-open-PRs workflow — has been **removed**. It rewrote `dev` history (breaking every open PR) and was blocked by `dev`'s force-push protection anyway. The merge-at-promotion reconcile replaces it.

***

## Standard Release Process

### When to use

Use the standard process for the next minor or major — new features that have accumulated on `dev` and you're ready to promote to stable.

### Step-by-step

**1. Merge all work to `dev` via normal PRs**

All commits that should ship must be on `dev`. Semantic-release reads conventional commit messages (`feat:`, `fix:`, `chore:`, etc.) to determine the version bump:

*   `feat:` → minor bump (e.g. `1.5.x` → `1.6.0`)
*   `fix:` → patch bump (e.g. `1.5.0` → `1.5.1`)
*   `feat!:` or `BREAKING CHANGE:` → major bump

`chore:`, `docs:`, `style:`, etc. produce no version bump on their own.

**2. Cut a final RC for confirmation (recommended)**

Go to **Actions → Release: Semantic Version → Run workflow**, branch `dev`, leave `ff_target` empty. This produces `vX.Y.Z-rc.N` and confirms the version stable will produce. Install and verify. (No effect on `main`.)

**3. Promote dev → main**

Copy the SHA of the verified RC (or `dev`'s current HEAD). Go to **Actions → Release: Semantic Version → Run workflow**, branch `main`, paste the SHA into the `ff_target` input.

The workflow runs, in order:

1.  **Reconcile `dev` (merge pre-step).** If interim hotfixes have made `main` *not* an ancestor of `dev`, the workflow checks out `dev` at `ff_target` and merges `main` into it — a single **ancestry-only** merge commit. The merge tree is asserted to equal `dev`'s tree (version-bump files — `CMakeLists.txt` and `features/**/Shaders/Features/*.ini` — are resolved to `dev`'s values). **Any change on `main` outside that version-file allowlist hard-fails the run before any push** — that is the tripwire for a non-`dev`-sourced commit having landed on `main`. The merge is **fast-forward pushed onto `dev`** (no force; the App's PR-bypass authorizes it), and the promotion **retargets** to this merge commit. If `main` is already an ancestor of `dev`, this step is a no-op.
2.  **Fast-forward `main`** to the (possibly retargeted) commit — no PR, no merge commit on `main`.
3.  Auto-bump any feature `.ini` versions whose shaders or code changed since the last stable tag.
4.  Run `semantic-release`, which determines the next stable version (e.g. `v1.6.0`), updates `CMakeLists.txt`, and commits `chore(release):` back to `main`.
5.  Push the new tag (`v1.6.0`) and create a draft GitHub release with auto-generated notes.
6.  **Dedup release notes (best-effort).** Strip from the new release's notes any fix already shipped in an interim hotfix on the current line (matched via `cherry picked from commit` trailers and PR numbers), so entries aren't duplicated. This step never fails the run.
7.  **Fast-forward `dev`** to absorb the `chore(release):` commit so the two branches reconverge.

`dev` is never rewritten at any step.

**4. Wait for the build to complete**

The tag push automatically triggers `Release: Build Artifacts`. Watch it under **Actions** — it will compile the DLL, validate shaders, and upload packaged `.7z` artifacts to the draft release.

If the build does not appear within a minute of the tag being created, see [Build artifacts are missing](#build-artifacts-are-missing-from-the-draft-release).

**5. Review and publish the draft release**

Open the draft release on GitHub. Review the auto-generated release notes, edit as needed, then publish.

**6. Nexus dry run fires automatically**

Publishing triggers `Release: Nexus Upload Trigger`, which always runs as a **dry run**. It queries Nexus for each mod and prints a version table in the Actions summary — no files are uploaded. Review it to confirm the planned versions look correct.

**7. Run the real Nexus upload**

Go to **Actions → Nexus: Upload Release → Run workflow**. Enter the tag, include the v, so not `1.6.0` but `v1.6.0`, set `dry_run: false`(the text is:`If true, do not upload to Nexus; only report the planned upload`), and run.

The workflow uploads core and any features with a bumped `.ini` version. Already-present versions are skipped automatically, so re-running is always safe.

Any failed uploads can be manually uploaded.

**8. Add the changelog to the nexus page**

The current nexus API does not allow passing on changelogs, so this will need to be manually uploaded, you can just copy paste the release notes from the github release and post them into the changelog window on nexus.

***

## Patch Release Process (any line)

Use this for any patch — current line *or* an older line. The flow is identical except for the final dispatch target. The hotfix branch acts as a verification staging area; the auto-built `-prNNNN` prerelease from PR checks gives you a real artifact to install and test before cutting the release.

**1. Land the fix on `dev` first (normal PR flow), if applicable**

If the fix is also relevant to current `dev`/`main`, land it on `dev` via normal flow. Skip if the fix only applies to an older line that no longer matches `dev`.

**2. Dispatch the hotfix candidate workflow**

Go to **Actions → Release: Hotfix Candidate → Run workflow**. Inputs:

*   `release_line`: e.g. `1.5`. Leave empty to auto-detect the latest stable tag.
*   `scope`: `fix-only` is the default and safest.
*   `commits`: optional explicit SHAs to cherry-pick instead of the scope filter.
*   `Plan only`: true to plan only, will do a dry-run where it reports what commits will be pushed.

The workflow creates `hotfix/X.Y.x` from the latest stable tag on that line if it doesn't already exist, cherry-picks eligible commits from `dev` (with `-x`, so each carries a `cherry picked from commit` trailer), and opens a PR against `hotfix/X.Y.x`. Breaking changes are always skipped. Multiple fixes can be batched in one candidate by re-dispatching before merging.

**3. Install the prerelease and verify**

PR checks build the candidate and publish a `vX.Y.Z-prNNNN` prerelease. Install it, verify the fix, and check for regressions. If the candidate is bad, close the PR and re-dispatch (auto-supersedes prior candidates on the same line).

**4. Merge the candidate PR**

Standard PR merge against `hotfix/X.Y.x`. Don't squash.

**5. Cut the release** — branches depending on whether you're patching the **current** stable line or an **older** line:

*   **Current line** (`main` is still on `X.Y`): dispatch **Release: Semantic Version**, branch `main`, with `ff_target` set to the **hotfix-staging tip** — the *second parent* of the candidate merge commit, **not** the `hotfix/X.Y.x` tip (which is a merge commit `main`'s protection rejects):

    ```bash
    git rev-parse origin/hotfix/X.Y.x^2
    ```

    The workflow fast-forwards `main` to that SHA, runs semantic-release to cut `vX.Y.Z+1`, and publishes a draft release. **`dev` is not touched** — the dev reconcile is intentionally skipped for hotfix-source promotions. `dev` is reconciled at the *next* minor/major promotion via the merge pre-step (which folds these cherry-picked commits — and their `chore(release):` bump — into `dev`'s ancestry, version files resolved to `dev`).

*   **Older line** (`main` has shipped a newer minor/major): dispatch **Release: Semantic Version**, branch `hotfix/X.Y.x`, leave `ff_target` empty. Semantic-release sees the latest stable on the `X.Y` channel as the baseline and produces the next patch.

**6. Build, publish, Nexus** — same as steps 4–8 of the [Standard Release Process](#standard-release-process).

**7. Clean up**

The `hotfix/X.Y.x` branch can be left in place for future patches on the same line (the candidate workflow reuses it) or deleted if no further patches are expected.

***

## RC Releases

RC releases let you ship a pre-release for testing before committing to a stable version.

*   Go to **Actions → Release: Semantic Version → Run workflow**, branch `dev`, leave `ff_target` empty.
*   Semantic-release creates a pre-release tag like `v1.6.0-rc.1`, then `v1.6.0-rc.2` on the next run, etc. **No effect on `main`.**
*   RC tags are pre-releases — `Release: Nexus Upload Trigger` skips them (only stable tags, those without `-`, are uploaded).
*   `Release: Build Artifacts` fires automatically on the RC tag push — same as stable releases.

### Version escalation between RC and stable

Semantic-release computes the stable version by analyzing **all commits since the last stable tag** on `main`, not since the last RC tag. The RC tags only exist on the `rc` channel; when running stable on `main`, semantic-release operates on the default channel and treats the last stable tag as the baseline.

This means a post-RC commit can escalate the version **only if its bump level exceeds what the RC series was already targeting**:

| RC was targeting | Post-RC commit | Stable result | Escalation? |
|---|---|---|---|
| `v1.6.0` (minor) | `feat:` | `v1.6.0` | No — already minor |
| `v1.6.0` (minor) | `fix:` | `v1.6.0` | No |
| `v1.5.1` (patch) | `feat:` | `v1.6.0` | **Yes — escalates to minor** |
| `v1.6.0` (minor) | `feat!:` | `v2.0.0` | **Yes — escalates to major** |
| `v1.5.1` (patch) | `fix:` | `v1.5.1` | No |

**Cutting another RC before going stable is the safe approach when in doubt.** If a new commit could escalate the version, run RC again first — the new RC tag will reflect the escalated version, making the final stable version explicit and testable before you commit to it.

To promote an RC to stable, follow steps 2–8 of the [Standard Release Process](#standard-release-process) — dispatch on `main` with the verified RC's SHA in `ff_target`.

***

## Troubleshooting

### Semantic-release reports "no release needed"

Semantic-release found no `feat:` or `fix:` commits since the last tag. Either:

*   The new commits are all `chore:` / `docs:` / `style:` — these intentionally produce no release.
*   You are running on the wrong branch or against the wrong base tag.

If you need to force a patch release anyway, add an empty fix commit:

```bash
git commit --allow-empty -m "fix: trigger release"
git push origin dev
```

Then re-run the workflow.

### Build artifacts are missing from the draft release

The build auto-triggers from the tag push via `RELEASE_PAT`. If it is missing, check:

1.  **`RELEASE_PAT` is expired or missing** — the most common cause. Regenerate the token, update the repo secret, and manually trigger **Actions → Release: Build Artifacts** on the tag to recover this release.
2.  **The build ran but failed** — check the Actions log. Common causes are shader validation errors or a flaky submodule checkout. Fix and re-run.
3.  **App bypass not set** — if the release App is not in the PR-bypass list for the branch being released, the `chore(release):` push fails and no tag is created, so no build triggers. Check the `Release: Semantic Version` run log and confirm the App is in the bypass list for **both `main` and `dev`** (see [Prerequisite](#prerequisite-one-time-critical)).

### Promotion hard-fails with "main carries non-dev-sourced changes outside the version-file allowlist"

The merge pre-step (dev→main promotion) merged `main` into `dev` and found a change on `main` that is **not** a version-file bump and **not** present on `dev`. This is the intentional tripwire: something landed directly on `main` that never came from `dev` (a manual hotfix commit, an out-of-band edit, etc.).

The run mutates nothing — all assertions precede the first push. Reconcile manually: get that commit onto `dev` (cherry-pick or PR), then re-dispatch the promotion. The allowlist is `CMakeLists.txt` and `features/**/Shaders/Features/*.ini`; only those paths may legitimately differ between `main` and `dev` at promotion time.

### Nexus upload fails with authentication error

`UNEX_APIKEY` is missing, expired, or belongs to an account that doesn't own the mod pages
Regenerate the API key at nexusmods.com → user settings → API keys, update the `UNEX_APIKEY` repo secret

### Nexus upload fails with "file\_group\_id is empty" or "000000"

*   A feature has `autoupload = true` in its `[Nexus]` ini section but `nexusfilegroupid` is not set or is a placeholder
*   Find the feature's ini file at `features/<Feature Name>/Shaders/Features/<Name>.ini` and add `nexusfilegroupid = <actual_id>` to the `[Nexus]` section
*   The file group ID is visible in the Nexus mod page URL when managing files

### Nexus upload skips a mod with "version already exists"

Reruns are safe. If you need to replace the file, do it manually through the Nexus web UI.

### Semantic-release fails mid-run (dirty working tree or push rejected)

The feature version auto-bump step may have produced a conflict, or the bot account lacks push access to the branch being released. Check the `Apply feature version bumps` step log. If the bump commit was partially applied, reset the branch to the last good commit and re-run.

### "The release X.Y.Z on branch hotfix/X.Y.x cannot be published as it is out of range"

Semantic-release's maintenance-branch contract: `hotfix/X.Y.x` is only valid once `main` has shipped a release on a newer minor or major. If `main` is still on the same line as the hotfix branch, the maintenance range is empty and semantic-release refuses to publish. Use the [Patch Release Process](#patch-release-process-any-line) **current-line** flow instead — promote on `main` with `ff_target = $(git rev-parse origin/hotfix/X.Y.x^2)`.

### `ff_target` rejected with "not a fast-forward of main" (hotfix-staging source)

Hotfix-source promotions still require a clean fast-forward: `main` must be an ancestor of `ff_target`. You likely passed the `hotfix/X.Y.x` tip (a merge commit) instead of its second parent. Use:

```bash
git rev-parse origin/hotfix/X.Y.x^2
```

> Note: **dev-source** promotions no longer require `main` to be an ancestor of `ff_target`. A diverged `main` (from interim hotfixes) is expected and is resolved automatically by the merge pre-step. The validation only enforces that `ff_target` is reachable from `dev`.

### Draft release has wrong or missing release notes

Edit the draft release body directly on GitHub before publishing. The notes are generated from conventional commits; you can add context, screenshots, or upgrade instructions by hand. (The best-effort dedup step only removes already-shipped interim-hotfix entries; it never adds or rewrites other lines.)

### RC artifacts are stale when promoting to stable

The stable build runs from the stable tag, not from an RC tag, so it always produces a fresh build. RC artifacts in GitHub releases are separate and are not reused.

***

## Hotfix branch naming

Hotfix branches represent a **maintenance line**, not a single patch:

    hotfix/1.5.x   ← correct (the 1.5 line)
    hotfix/1.5.1   ← wrong (semantic-release won't match this)

See [Patch Release Process](#patch-release-process-any-line) for how patches are cut on either the current line (via `ff_target = origin/hotfix/X.Y.x^2` into `main`) or an older line (semantic-release directly on `hotfix/X.Y.x`).
