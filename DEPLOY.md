# Deploy

**Deploy** in the main menu (or `futils deploy`) deploys a Fabric git repo to its target workspaces. It reads from origin, never from your working tree, and needs no `parameter.yml` or deployment pipelines.

Every setting named below lives under **Manage customers → Edit customer**, and each has a `?` info box in the menu.

## How a deploy runs

1. Reads Fabric items from `origin/<branch>` of the mapped repos. The branch is detected from `origin/HEAD` (falling back to `main`, then `master`) unless the customer pins one.
2. Compares every item against its target workspace: new, changed, or orphan (exists only in the target).
3. Translates references from the baseline environment to the target environment by item name.
4. Shows the compare and asks before continuing. Every deploy is a dry-run until you confirm.
5. Publishes the items you selected via [item create/update definition](https://learn.microsoft.com/en-us/rest/api/fabric/core/items), then offers orphan deletion and post-deploy runs, and writes a deploy report.

## Setup

The first time you choose **Deploy** for a customer, setup is guided: pick the repo, pick the baseline environment (the one the code in git belongs to), and map folders to workspaces. futils saves the answers to config as you go.

- **Mappings.** Each top-level repo folder deploys to its own workspace per environment, or one mapping covers the whole repo. Setup challenges cross-environment slips, such as mapping a TEST folder to a DEV workspace, and rejects duplicate mappings.
- **Multiple repos.** A customer can deploy from more than one repo.
- **Branch.** Auto-detected, or pinned per customer: `origin/dev`, a release branch, whatever fits your flow.
- **Reference-only workspaces.** Workspaces that are looked up during rebind but never deployed to are listed on the environment like any other.
- **Common workspaces.** Workspaces every environment reads from, such as a shared ingest workspace with a mirrored database, are listed once on the customer. References into them deploy unchanged everywhere.
- **Per-mapping baseline workspaces.** Limit a mapping's reference resolution to one baseline and target workspace pair when the environment-wide lookup would be ambiguous.

## Compare

Every deploy starts with a summary of new, changed and orphan items per mapping, with per-part content diffs. The same compare is available as an HTML report (line numbers, folded context) that opens in your browser.

Reports are compared on their semantic dataset binding. Fabric normalizes `definition.pbir` on import, and a plain text compare would flag every rebound report as changed forever.

## Reference rebinding

GUIDs baked into git are translated to the target environment by item name. That covers:

- Lakehouse, workspace and SQL endpoint references in notebooks, in both GUID and name form.
- Direct Lake connections in semantic models, both the OneLake and the SQL endpoint flavour, including a SQL endpoint host kept in an M parameter (`IsParameterQuery=true`).
- Report dataset bindings in `definition.pbir`.
- OneLake shortcut targets in `shortcuts.metadata.json`, so an internal shortcut follows the promotion instead of pointing back at dev. External targets (ADLS, S3) are left untouched.

References that can't be resolved are listed with likely causes and fixed interactively: register the workspace they live in, map an override to a specific item, or ignore. A reference into a workspace that is on no environment and isn't common prompts once per workspace: mark it common, or register it on an environment.

For anything the automatic pass doesn't cover, add reference overrides or custom substitutions. Both are environment-agnostic find-and-replace rules, literal or resolved by name, optionally regex.

## Item types

| Item type | Behaviour |
|-----------|-----------|
| Variable library | Deployed first, since anything may reference it. After publish, futils activates the value set named after the target environment, the same convention as fabric-cicd. With no matching value set, the target's active set is left untouched. |
| Environment | A deploy only stages its Spark compute settings and libraries. futils then offers to run the environment publish, which can take minutes, and tracks it to completion. Declining leaves it staged for a manual publish. |
| Warehouse, SQL database and other definitionless items | Created as shells with their `.platform` `creationPayload` (collation, schema support) intact, and compared on description. |
| Lakehouse | A new lakehouse is held until its SQL analytics endpoint finishes provisioning, so later rebinds resolve. |
| Data pipeline | Pipelines that invoke other repo pipelines publish in dependency order, so the invoked pipeline exists before the invoker references it. |
| Notebook | `.ipynb` notebooks publish with `format=ipynb`, and definition parts are ordered the way the notebook API requires (content before settings). |

## Options

- **Cherry-pick.** Select exactly which items deploy.
- **Orphan cleanup.** Items that exist only in the target can be deleted in a separate, separately confirmed pass. Data-bearing orphans such as lakehouses and warehouses take an extra confirm that names each one, since deleting them destroys their tables and files.
- **Workspace folders.** New items land in the workspace folder that mirrors their path in the repo, and the folder tree is created as needed. Fabric's own git sync doesn't reproduce folders. Existing items aren't moved.
- **Excluded item types.** Leave whole item types out of compare and deploy.
- **Schedules toggle.** Keep schedules out of compare and deploy, so schedules configured directly in TEST or PROD survive.
- **Backend.** Per-item create/update is the default. The bulk-import backend (one API call per workspace, Fabric resolves dependency order) is opt-in per customer.
- **Post-deploy runs.** Register notebooks and data pipelines to be offered for execution after a successful deploy. They run one after another by default. In parallel mode they run by run order instead, and notebooks that share a run order are submitted together in groups of up to five on one high-concurrency Spark session, so only the first pays the session start.
- **Deploy history.** A timestamped HTML deploy report is written to a repo folder after each real deploy.
