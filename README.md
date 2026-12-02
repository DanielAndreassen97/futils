# futils

Terminal UI for Microsoft Fabric. Open one menu and run notebooks and pipelines, refresh semantic-model tables, copy items between workspaces, and deploy a git repo to Fabric with a compare before anything changes. No flags to remember: every flow is a guided prompt.

![demo](demo.gif)

## Features

- **Deploy from git.** Deploys a Fabric git repo to its target workspaces straight from origin, never from your working tree. Every deploy starts as a dry-run compare, and references to lakehouses, workspaces and SQL endpoints are rebound to the target environment by item name. No `parameter.yml` or deployment pipelines needed. See [DEPLOY.md](DEPLOY.md).
- **Schema compare.** Compare lakehouse table schemas between two workspaces and see added, removed and changed tables and columns before you promote.
- **Manage workspaces.** Create, rename and delete workspaces without opening the portal. Opening one lists every item in it, and you can run, refresh, move, rename or delete an item right there. A rename or delete also updates every config entry that names the workspace, so it can't silently break a deploy.
- **Run notebooks and pipelines.** Pick a customer, environment and notebook, override its Papermill parameters, and submit. futils polls until the job completes.
- **Refresh tables.** Multi-select tables in a semantic model and trigger an [Enhanced Refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/asynchronous-refresh). Calculated tables and calculation groups are filtered out.
- **Move items.** Copy Reports, Semantic Models and Notebooks to another workspace, one or many at a time. Reports can be rebound to a semantic model in the destination.
- **Favourites.** Pin the notebooks and parameters you actually use, so the run flow lists them first.
- **Multiple customers.** Each customer has an environment ladder such as `DEV, TEST, PROD`, and each environment maps to one or more workspaces.

## Install

Runs on macOS, Linux and Windows.

### Homebrew (macOS/Linux)

```sh
brew install DanielAndreassen97/tap/futils
```

### Scoop (Windows)

```powershell
scoop bucket add futils https://github.com/DanielAndreassen97/scoop-bucket
scoop install futils
```

### Go

```sh
go install github.com/DanielAndreassen97/futils@latest
```

### Download binary

Download from [GitHub Releases](https://github.com/DanielAndreassen97/futils/releases/latest) and add to your PATH.

### If macOS says the app can't be verified

Release binaries aren't signed or notarized yet, so macOS may block the first run, also after a Homebrew install. Approve it under **System Settings → Privacy & Security → Open Anyway**, or clear the quarantine flag:

```sh
xattr -d com.apple.quarantine "$(which futils)"
```

### Verifying releases

Every release ships a `checksums.txt`, an SPDX SBOM per archive, and a signed [SLSA build provenance](https://slsa.dev/) attestation. To check that an artifact was built by this repo's release workflow and nowhere else:

```sh
gh attestation verify futils_Darwin_arm64.tar.gz --repo DanielAndreassen97/futils
```

Worth doing, since futils handles your Entra ID tokens.

## Prerequisites

- A workspace on Fabric (F), Premium (P), Premium Per User or Embedded (A/EM) capacity. Power BI Pro lacks the Fabric APIs for notebook runs and item copy.
- An Entra ID account with Contributor or higher on the workspaces you target. Renaming and deleting workspaces needs Admin.
- For deploy: a local clone of a [Fabric git-integrated](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration) repo. futils deploys what is on origin, so commit and push first.

## Getting started

A customer in futils is a named set of environments, and an environment is a named set of workspaces. If you only work in your own organisation, add one customer for it.

1. Run `futils`. The main menu opens.
2. Choose **Manage customers → Add customer** and type a name. futils drops you straight into that customer's settings.
3. Choose **Add environment** and name it, for example `DEV`. A browser window opens for Microsoft sign-in, and futils then lists the workspaces you can reach. Tick the ones that belong to the environment.
4. Repeat for `TEST` and `PROD` if you have them.
5. Press `m` for the main menu and pick an action. futils asks for customer, environment and item as it goes.

Deploy needs a repo and folder mappings on top of this. futils guides you through that the first time you choose **Deploy**. See [DEPLOY.md](DEPLOY.md).

## Try it without a tenant

```sh
futils demo
```

Demo mode runs every flow offline against a fake Fabric tenant with DEV, TEST and PROD environments, including a full deploy with compare, rebind and post-deploy runs. It seeds a sandbox under `/tmp/futils-demo` and leaves your real setup untouched. A DEMO MODE banner shows while the fake tenant is active.

To script subcommands against the sandbox, seed it with `futils demoseed` and prefix commands with `FUTILS_DEMO=1 FUTILS_CONFIG=/tmp/futils-demo/config.json`.

## Using the menu

The main menu has two groups. **Actions** holds the features above. **Settings** holds **Manage customers** (add, edit, remove, list) and **Clear cached credentials**.

| Key | Does |
|-----|------|
| `↑` `↓` | Move |
| `1` to `9` | Jump straight to an option |
| typing | Filter the list in pickers |
| `space` | Toggle in multi-select lists |
| `enter` | Select or confirm |
| `?` | Explain the highlighted setting |
| `esc` | Back one screen |
| `m` | Main menu |
| `q` | Quit |

The keys that apply are always shown at the bottom of the screen.

### Shortcuts

Every menu entry can also be opened directly from the shell. These are shortcuts into the same guided flow, not a scriptable CLI: they take no flags and still prompt for each choice.

```sh
futils run            # Run notebook
futils runpipeline    # Run pipeline
futils refresh        # Refresh tables
futils move           # Move item
futils deploy         # Deploy
futils schemacompare  # Schema compare
futils workspaces     # Manage workspaces
futils favourites     # Edit a customer's favourites
futils add            # Add customer
futils edit           # Edit customer
futils remove         # Remove customer
futils list           # List customers
futils logout         # Clear cached credentials
futils demo           # Open the menu against a fake tenant
futils version        # Show version
futils help           # Show this list
```

## Configuration

Config lives at `~/.config/futils/config.json` (macOS/Linux) or `%APPDATA%\futils\config.json` (Windows). Set `FUTILS_CONFIG=/path/to/other.json` to use another file, which is handy for demos and testing.

Everything is managed from the TUI (`futils` → Manage customers). Each customer has:

- **Environments.** An alias such as `TEST` that maps to one or more workspace names, such as `DW - TEST - Config` and `DW - TEST - SemMod`.
- **Deploy setup.** Optional, and guided the first time you deploy. See [DEPLOY.md](DEPLOY.md).
- **After deploy.** Post-deploy runs and a deploy-history folder.
- **Favourites.** Pinned notebooks and parameters for the run flow.

## Authentication

futils uses the OAuth2 authorization code flow with the Azure CLI public client ID. A browser window opens for Microsoft login the first time you use a customer. Tokens are cached in your OS keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service) and refreshed silently, so you typically stay logged in for months. `futils logout` clears them.

### Guest accounts and tenants

futils signs in to your account's own tenant by default. That is wrong when you are a guest in the customer's tenant: a customer added for Contoso would list Fabrikam's workspaces. Bind the customer to its tenant to fix that:

- **futils asks on its own.** When you sign in for a customer that has no tenant and no environments yet, and your account belongs to more than one tenant, futils lists them and asks which one the customer is in. It then shows how many workspaces are visible there, so you can confirm the pick.
- **Or set it yourself** under **Edit customer → Tenant**. If the tenant list can't be fetched, you can type a tenant ID or a domain.

Customers without a tenant keep using your account's own.

## APIs used

| API | Purpose |
|-----|---------|
| **Fabric Items API** (`api.fabric.microsoft.com`) | Workspace resolution, item listing, `getDefinition`, item create/update/delete, bulk import, notebook run and status, lakehouse SQL endpoint lookup |
| **Power BI REST API** (`api.powerbi.com`) | Enhanced Refresh trigger and polling, report rebind |
| **OneLake** | Lakehouse table schemas for schema compare |
| **Microsoft Entra ID** | OAuth2 authentication with token caching |

Throttling and transient network failures are retried with backoff.

## License

MIT
