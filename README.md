# getprepd-deploy

The family pilot's release, and nothing else (brief 15 stage 1, question 16, option 1). A template kept in the private repository at `deploy/public-repo/`. Joe copies this folder's contents into the small **public** repository `getprepd-deploy`. How to release: the private repository's `docs/runbooks/release.md`.

Why a separate public repository: GitHub gives a public repository environments and required reviewers on its free plan, and a private one needs Enterprise for reviewers ([Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)). So the pilot's keys live here, in an environment that waits for Joe's approval, and the private repository holds none.

**Nothing in this repository is secret.** It holds this README and one workflow. The keys are in its `pilot` environment, which GitHub never shows.

## Safe by design

Joe sets these when he makes the repository. Each one is why the keys stay out of reach:

1. **The only trigger is Run workflow** (`workflow_dispatch`): no `push`, `pull_request`, `pull_request_target`, schedule or anything else. Nobody else's pull request can run anything here.
2. **The environment's secrets reach only the job that names it, and only after Joe approves the run.** Settings, Environments, `pilot`:
   - **Required reviewers:** Joe.
   - **Prevent self-review:** off. Joe starts and approves his own releases; with it on he couldn't approve them.
   - **Deployment branches and tags:** Selected branches and tags, **`main`** only. The workflow that runs is the one reviewed on `main`; the `pilot-*` tag is the private repository's, given as the run's input.
3. **Settings, Actions, General:**
   - Workflow permissions: **Read repository contents and packages permissions**.
   - **Allow GitHub Actions to create and approve pull requests:** off.
   - Fork pull request workflows: require approval for all external contributors (nothing would run anyway, with no pull request trigger).
4. **Only Joe can push:** no collaborators. A ruleset on `main` (Settings, Rules, Rulesets): restrict deletions, block force pushes, and require a pull request, with only Joe able to bypass.
5. **Its logs are public.** The release writes its own output to a file on the runner, never the log, so the log shows only the release's summary, its error lines, and its last lines if it stops. It keeps no artifacts. The run's summary (the tag, the site's address, what was checked) is public too, and holds no family's data.

## The environment `pilot`

| Name                                                                                                                                                                   | Kind      | What                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `GETPREPD_DEPLOY_KEY`                                                                                                                                                  | secret    | the private half of a read-only deploy key on `joesquee/getprepd`                                                                             |
| `GETPREPD_READ_TOKEN`                                                                                                                                                  | secret    | a fine-grained token for `joesquee/getprepd` only, read-only: Contents, Pull requests, Checks. The release reads the tag's CI results with it |
| `SUPABASE_ACCESS_TOKEN`                                                                                                                                                | secret    | from the Keychain, `getprepd-supabase-access-token`                                                                                           |
| `SUPABASE_DB_PASSWORD`                                                                                                                                                 | secret    | from the Keychain, `getprepd-supabase-trial-db`                                                                                               |
| `CLOUDFLARE_API_TOKEN`                                                                                                                                                 | secret    | from the Keychain, `getprepd-cloudflare-api-token`                                                                                            |
| `PILOT_PROJECT_REF`, `PILOT_SUPABASE_URL`, `PILOT_SUPABASE_PUBLISHABLE_KEY`, `PILOT_SITE_URL`, `PILOT_HELP_EMAIL`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_PAGES_PROJECT` | variables | as in the private repository's `docs/hosting-and-secrets.md`                                                                                  |
