# Contributing to twblazor.templates

Thanks for helping improve the project. This guide covers the local preview, the repository setup, theme sync and the release process.

## Work on it

```bash
dotnet build TwBlazor.Templates.slnx
dotnet test TwBlazor.Templates.slnx
dotnet pack src/TwBlazor.Templates.Cli -c Release -o artifacts
```

Run the CLI from source against the templates in this repository:

```bash
dotnet run --project src/TwBlazor.Templates.Cli -- new MyApp --templates templates/twblazor
```

### Check the template tool before creating an app

The published tool lives at [nuget.org/packages/twblazor.templates](https://www.nuget.org/packages/twblazor.templates). `scripts/pre-create-template.ps1` checks the installed global tool against the latest NuGet version and prompts before updating it:

```powershell
# Check only
./scripts/pre-create-template.ps1

# Check, then pass the same arguments to twblazor new
./scripts/pre-create-template.ps1 MyApp -t blank
```

It skips the check when `--templates` points at a local template source.

## Preview the templates

The solution includes a Server preview app that links the template's shared `ui` files, so edits to the templates show up immediately:

```bash
cd preview/TwBlazor.Templates.Preview
npm install
npm run build:css
dotnet run
```

The first two commands are needed once. After that the project rebuilds the stylesheet on every build when `node_modules` exists. `wwwroot/css/output.css` is generated and ignored.

In Visual Studio, choose the **Preview** launch profile in the toolbar, or right-click `TwBlazor.Templates.Preview` and choose **Set as Startup Project**. The profile is stored in `TwBlazor.Templates.slnLaunch` so it is shared with everyone who opens the solution.

The templates deliberately contain no WSL launch profile. Visual Studio may still list **WSL** as an optional debug target when the .NET WSL debugging component is installed; leave it unselected and use the `http` or `https` profile. The shared `Preview` launch profile is pinned to `http`.

The preview routes are:

- `/` - dashboard layout
- `/sidebar` - sidebar layout
- `/navbar` - navbar layout
- `/blank` - blank layout
- `/settings` - settings page

The preview project uses the published `twblazor` package and is Server-only. To generate a complete app in Server, WebAssembly or Auto mode, use `preview.ps1`:

```powershell
.\preview.ps1 -Interactivity server -Layout dashboard
.\preview.ps1 -Interactivity wasm -Layout dashboard
```

The script writes the app to `artifacts/preview/<name>`, restores packages, builds the Tailwind stylesheet with npx and starts it with the HTTP launch profile.

| Option | Effect |
| --- | --- |
| `-Interactivity server\|wasm\|auto` | Render mode. Default: `server`. |
| `-Layout dashboard\|sidebar\|navbar\|blank` | Template layout. Default: `dashboard`. |
| `-Open` | Open the generated `.slnx` in Visual Studio instead of running it. |
| `-NoRun` | Generate the app without starting it. |
| `-NoRestore` | Skip `dotnet restore`. |
| `-NoNpm` | Skip the Tailwind stylesheet build. |

The repository solution contains the CLI, the tests and the preview app. Visual Studio's "install extra components" prompt is about the workloads it infers, not the `.slnx` format. The checked-in `.vsconfig` asks for the ASP.NET and web development workload, which is what the solution and the generated apps need. Generated apps also include the `.vsconfig` and the web projects, so they should not ask for the desktop workload.

Running a WebAssembly preview in Debug does not need the WebAssembly AOT tools. If you later publish with AOT, install them with `dotnet workload install wasm-tools`.

### Screenshots

The README screenshots are captured from the preview routes with Playwright at 1440x1050, with the preview layout switcher hidden so the image shows only the template. Playwright is a temporary tool, not a project dependency. Start the preview app, then run:

```powershell
./scripts/screenshot-templates.ps1
```

The script writes `images/templates/dashboard.png`, `sidebar.png`, `navbar.png` and `blank.png` at 1440x1050. Pass `-BaseUrl` if the preview is running somewhere other than `http://localhost:5300`.

The README shows each screenshot under its own template heading, outside any table, with the same `width="600"`, so all four render at the same size. Keep the width and the capture size the same for every template.

## How the templates are organised

```
templates/twblazor/
  .template.config/     dotnet new symbols and option names
  host/                 Program.cs, App.razor, wwwroot for every app
  client/               Program.cs and imports for the .Client project
  ui/                   pages, layouts, navigation and Theme.cs shared by all modes
```

`template.json` copies `ui/` into the host project for Server and into the `.Client` project for WebAssembly and Auto, renames the chosen layout and home page, and drops the layouts that were not chosen.

## Repository layout

```
src/TwBlazor.Templates.Cli/   the twblazor command and packable tool
templates/twblazor/           the dotnet new template
preview/                      the Server preview app linked to the template UI
tests/                        tests for the parser, template and locators
scripts/                      release, theme sync and screenshot helpers
.github/workflows/            CI, PR checks, theme sync and NuGet publishing
preview.ps1                   generates and runs a preview app
.vsconfig                     the Visual Studio workload the solution needs
global.json                   pins the .NET 11 SDK
```

## Keeping Theme.cs in sync

`templates/twblazor/ui/Theme.cs` is generated from the default theme in the main `twblazor` repository. The canonical source is currently `src/TwBlazor.Theme/Theme.cs`; the sync also checks `src/Theme/Theme.cs` first if the file moves. This is a template copy, not a live dependency: a generated app pins a `twblazor` package version, so its `Theme.cs` must match that version.

Every twblazor release is followed by a twblazor.templates release with the same version. When twblazor publishes, its release workflow sends a `twblazor-release` repository dispatch to this repository, and the **Update twblazor** workflow:

1. waits until that `twblazor` version is listed on NuGet.org,
2. syncs `Theme.cs`, the package references and the template README with `update-twblazor.ps1`,
3. builds and tests, then commits the update straight to `main` (the commit message carries `[skip ci]`, so the push does not start a release by itself), and
4. starts **Publish Release** with that exact version, which then waits for approval in the `release` environment.

If this repository already has that version, or a later one, nothing is released. The workflow can also be run from **Actions > Update twblazor > Run workflow**, with a version or blank for the latest stable twblazor release, for example if a release dispatch failed.

The workflow uses the same `twblazor-release` GitHub App as the main repository. Install the app on `twblazor.templates` with **Contents: read and write**, keep it on `main`'s ruleset bypass list so it can push the update commit, and add `RELEASE_BOT_CLIENT_ID` as a repository variable and `RELEASE_BOT_PRIVATE_KEY` as a repository secret. The main repository's `RELEASE_BOT_*` settings must belong to the same app, because its token sends the dispatch to this repository.

To do the same locally:

```powershell
# Check the committed theme against the pinned twblazor tag
./scripts/sync-theme.ps1 -Ref v3.0.0 -Check

# Update Theme.cs and all template package references to a specific version
./scripts/update-twblazor.ps1 -Version 3.1.0

# Or use a local twblazor checkout while developing
./scripts/update-twblazor.ps1 -Version 3.1.0 -Source ../twblazor/src/TwBlazor.Theme/Theme.cs
```

`sync-theme.ps1` removes the theme builder's live-reload handler, gives the theme the app namespace, and adds the template's editing notes. The release workflows run the check before they build, so a template can never be published with a theme that does not match its `twblazor` package reference.

## Release flow

`main` is the only long-lived branch. Work goes into short-lived branches named `feature/*`, `fix/*`, `bug/*` or `chore/*` and is merged into `main` by pull request.

- Pull requests to `main` run **PR Checks (main)**. Its **Verify Branch Policy** job checks the branch name.
- Every PR to `main` carries exactly one release label. **Release Bump Label** creates the labels and fails if the PR has none, more than one, or `release:none` mixed with a bump.
- On merge to `main`, **Publish Release** turns the label into a version, waits for the `release` environment approval, creates the tag, builds, tests, packs, publishes to GitHub Packages and NuGet.org and creates a GitHub Release.
- After each twblazor release, **Update twblazor** releases the same version automatically (see [Keeping Theme.cs in sync](#keeping-themecs-in-sync)).

### Version numbers

twblazor.templates follows twblazor's version. A twblazor `3.1.1` release is followed by twblazor.templates `3.1.1`.

A fix to the templates alone is still released with a label, so the two can differ for a while. If twblazor.templates is patched to `3.1.2` while twblazor is on `3.1.1`, twblazor's next release bumps from the higher of the two versions, so a patch becomes `3.1.3` for both and they match again.

### Release labels

| Label | Result |
| --- | --- |
| `release:major` | breaking change, e.g. `1.2.3` -> `2.0.0` |
| `release:minor` | backwards compatible change, e.g. `1.2.3` -> `1.3.0` |
| `release:patch` | fix, e.g. `1.2.3` -> `1.2.4`; applied automatically to new PRs |
| `release:none` | merge without releasing |

Versions live only in Git tags. MinVer derives the package version from the tag, so nothing in the repository stores or bumps a version.

The first release starts from no tag, so it is based on `0.0.0`. Apply `release:major` to make it `1.0.0`, or `release:patch` for `0.0.1`.

### Approve releases

Create an environment named `release` in the repository:

**Settings > Environments > New environment > release**

Add yourself as a **Required reviewer**. The `release` job in `publish.yml` then waits for your approval before it tags or publishes anything, including the releases that follow a twblazor release.

This repository's `release` environment is already configured with the owner as the required reviewer, and only `main` may deploy to it. Edit those rules under **Settings > Environments > release**.

### NuGet trusted publishing

Publishing uses NuGet.org **trusted publishing** (GitHub OIDC), the same model as the main twblazor release. No NuGet API key is stored in GitHub.

In the `twblazor` organization on nuget.org, open **Trusted publishing** and add a policy:

- Repository owner: `twblazor`
- Repository: `twblazor.templates`
- Workflow file: `publish.yml`
- Environment: `release`

The policy for `twblazor/twblazor` does not cover this repository. Add a separate policy for `twblazor/twblazor.templates`.

In GitHub, make sure the `NUGET_ORG_USERNAME` secret is available to this repository. If it is an organization secret, grant this repository access; otherwise add it as a repository secret. Its value is the NuGet.org username that owns the policy, for example `twblazor`.

### Branch protection

Make these checks required:

- `main`: **PR Checks (main)** (including **Verify Branch Policy**) and **Release Bump Label**

Keep the `twblazor-release` app on `main`'s ruleset bypass list. The release job uses the app token for checkout and tag pushes, and **Update twblazor** uses it to push the update commit to `main`. `GITHUB_TOKEN` is only used for the GitHub Release notes and to start **Publish Release**.

### Manual release

Run **Actions > Publish Release > Run workflow** from `main` and choose `major`, `minor` or `patch`. The same `release` environment approval applies.
