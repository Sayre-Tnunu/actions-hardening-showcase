# Chainguard Actions showcase: tj-actions/branch-names

A small, read-only demo of what a GitHub Action looks like, how a real one was
vulnerable, and what the Chainguard version of the same action changes.

**Demo repo.** It intentionally contains a workflow that uses a version of an
action with a known critical vulnerability. That workflow only runs when someone
with write access to this repo starts it by hand, so visitors and forks can't
trigger it.

## What's in here

Three workflows that are identical except for one `uses:` line:

| Workflow | Action | What it shows |
|---|---|---|
| [`1-upstream-v8-vulnerable.yml`](.github/workflows/1-upstream-v8-vulnerable.yml) | `tj-actions/branch-names` v8.2.1 | Affected by CVE-2025-54416 (critical) |
| [`2-upstream-v9-patched.yml`](.github/workflows/2-upstream-v9-patched.yml) | `tj-actions/branch-names` v9 | The maintainer's fix |
| [`3-chainguard-v9-hardened.yml`](.github/workflows/3-chainguard-v9-hardened.yml) | `chainguard-actions/tj-actions-branch-names` v9 | Chainguard's hardened copy |

And two reference files in [`docs/`](docs):

- [`upstream-v8.2.1-excerpt.yml`](docs/upstream-v8.2.1-excerpt.yml): the vulnerable lines.
- [`upstream-v9-vs-chainguard-v9.diff`](docs/upstream-v9-vs-chainguard-v9.diff): every line Chainguard changed in v9.

All three workflows only run when someone starts them by hand from the Actions
tab. Nothing runs on pushes or pull requests.

## The story in two minutes

1. **This is an action.** Open any of the three workflows. Each `uses:` line pulls
   in code someone else wrote and runs it in your pipeline, with your token and
   secrets.
2. **This is a real flaw.** `tj-actions/branch-names` reports the current branch
   name. In v8.2.1 and earlier, the action escaped the name safely and then
   undid that with `eval` (see the excerpt). A branch named like a shell command
   came out of the action as live shell syntax. The next step echoes it, and the
   shell runs it. That is
   [CVE-2025-54416](https://github.com/advisories/GHSA-gq52-6phf-x2r6), rated
   critical. The same action had another critical injection CVE in 2023
   ([CVE-2023-49291](https://github.com/advisories/GHSA-8v8w-v8xg-79rf)), and the
   same publisher's `tj-actions/changed-files` was compromised in March 2025.
3. **The maintainer fixed it in v9.** Workflow 2.
4. **Chainguard still found 7 more issues in v9.** Workflow 3 changes only the
   `uses:` line. The hardened copy strips newlines before writing outputs, quotes
   inputs used in pattern matching, pins nested actions to commit SHAs, and sets
   token permissions on the repo's own workflows. Every change is documented in
   [HARDENING.md](https://github.com/chainguard-actions/tj-actions-branch-names/blob/v9/HARDENING.md).
   Chainguard re-checks each new version and re-checks the whole catalog when a
   new attack pattern appears, so customers don't have to wait for a CVE.

Be accurate about step 4. The newline fixes are defense in depth. GitHub does
not allow newlines in branch names, so they are not a second live exploit.

## Live demo (optional, about 3 minutes)

This proves the flaw with a harmless payload that only prints a word.

1. Create a branch whose name is a shell command:

   ```sh
   git push origin 'HEAD:refs/heads/$({echo,INJECTED-CODE-RAN})'
   ```

2. In the **Actions** tab, run each workflow and pick that branch in the
   "Use workflow from" menu.
3. Open the **Print the branch name** step in each run. Expected output:

   | Workflow | Output | Meaning |
   |---|---|---|
   | 1. Upstream v8.2.1 | `Running on branch: INJECTED-CODE-RAN` | The branch name ran as a command |
   | 2. Upstream v9 | `Running on branch: $\(\{echo\,INJECTED-CODE-RAN\}\)` | Printed as text |
   | 3. Chainguard v9 | `Running on branch: $\(\{echo\,INJECTED-CODE-RAN\}\)` | Printed as text |

   These outputs come from simulating each version's logic in bash. Confirm them
   on your first real run before showing anyone.

4. Clean up right away. See [After the demo](#after-the-demo).

In the real attack, the branch name downloads and runs a script. With a
privileged workflow, that script can read secrets or push code.

Never check out the demo branch locally. Some shell prompt themes evaluate the
current branch name, which would run the payload on your laptop. The commands
here create and delete the branch without checking it out.

## After the demo

- [ ] **Delete the demo branch.** Other tools that list branch names, like bots
      or scripts, could run the name as a command too.

      ```sh
      git push origin --delete '$({echo,INJECTED-CODE-RAN})'
      ```

- [ ] **Prune your local copy** in case you fetched the branch:

      ```sh
      git fetch --prune
      ```

- [ ] **Optional: disable the vulnerable workflow** until the next demo:

      ```sh
      gh workflow disable "1. Upstream v8.2.1 (vulnerable)"
      ```

      Re-enable it before you present again:

      ```sh
      gh workflow enable "1. Upstream v8.2.1 (vulnerable)"
      ```

- [ ] **Optional: delete the demo runs.** The run logs keep the payload text.
      That's harmless and can be useful evidence, but you can remove them from
      the Actions tab or with `gh run delete <run-id>`.

Keep these rules for as long as the repo exists: no secrets, a read-only
workflow token, and manual triggers only. Adding any of those back is what
would make the vulnerable workflow dangerous.

## Your own workflow code

Chainguard hardens the action. The workflow file is still the customer's code.
All three workflows interpolate `${{ }}` into a shell command on purpose, to keep
the comparison fair. The safe pattern passes outputs through `env:`:

```yaml
- name: Print the branch name
  env:
    CURRENT_BRANCH: ${{ steps.branch.outputs.current_branch }}
  run: |
    echo "Running on branch: ${CURRENT_BRANCH}"
```

## Setup

- Put this repo in a GitHub org that is linked to a Chainguard org entitled to
  Chainguard Actions (`chainctl actions entitlement create`).
- If the org restricts which actions can run, allow `chainguard-actions/*`,
  `tj-actions/branch-names@*`, and nothing else for this repo.
- You'll notice a **Chainguard usage telemetry** step at the start of the
  hardened action. It is a best-effort usage check that fails open. See
  [telemetry and privacy](https://edu.chainguard.dev/chainguard/actions/telemetry/).

## Links

- Advisory: [GHSA-gq52-6phf-x2r6](https://github.com/advisories/GHSA-gq52-6phf-x2r6)
- Vulnerable code: [action.yml lines 79-81 at v8.2.1](https://github.com/tj-actions/branch-names/blob/v8.2.1/action.yml#L79-L81)
- Upstream v9: [tj-actions/branch-names@v9](https://github.com/tj-actions/branch-names/blob/v9/action.yml)
- Hardened v9: [chainguard-actions/tj-actions-branch-names@v9](https://github.com/chainguard-actions/tj-actions-branch-names/tree/v9)
- [Chainguard Actions overview](https://edu.chainguard.dev/chainguard/actions/overview/)
