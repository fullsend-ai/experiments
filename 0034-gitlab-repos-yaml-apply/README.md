---
title: "34. Apply repos.yaml on merge on GitLab"
status: Active
topics:
  - security
  - gitlab
  - installation
  - credentials
---

# 34. Apply repos.yaml on merge on GitLab

Date: 2026-12-16

Related: [fullsend#10013](https://github.com/fullsend-ai/fullsend/issues/10013),
ADR 0101 (forge scope, GitLab),
[fullsend#10170](https://github.com/fullsend-ai/fullsend/issues/10170),
[fullsend#10279](https://github.com/fullsend-ai/fullsend/issues/10279),
[fullsend#10321](https://github.com/fullsend-ai/fullsend/issues/10321),
experiment 0031 (GitLab ID token gate),
experiment 0033 (apply `repos.yaml` on merge under a mint `installer` role).

This document uses ASD-STE100 (Simplified Technical English).

## Hypothesis

ADR 0101 decides GitHub. On GitHub, an `installer` App and the mint let a
reviewed merge of `repos.yaml` install, upgrade and configure fullsend. No
admin must run the CLI. For GitLab, the ADR says only this: a project access
token with the Maintainer role, in a protected, masked variable. Three open
issues show that this does not work:

- MR pipelines cannot read a protected variable, so the dry run cannot
  authenticate (#10170).
- The role-credential registry provisions only Developer tokens
  (`internal/repos/gitlab_service_accounts.go`), so it cannot make the
  Maintainer token (#10279, #10321).
- A long-lived Maintainer token in the project is against ADR 0029.

GitLab has no Apps. This experiment tests whether other GitLab mechanisms
can give the same result: an admin grants an installer identity one time,
a project admin turns on protection one time, and after that each
onboarding, configuration change and upgrade is a merge request that the
team merges.

The proposed design:

- **Identity.** A group service account, `fullsend-installer`, is a
  Maintainer of the group. A group Owner adds it one time. All projects in
  the group get it, as all repositories get an App that is installed on the
  org.
- **Broker.** A broker outside the job holds the credential of the service
  account. A job asks the broker for a token with a GitLab ID token
  (`id_tokens`). The broker checks the signed claims. Then it creates a
  token for one project only, which expires the next day. The job revokes
  the token when it ends. The broker is the fullsend mint with a GitLab
  verifier, or the adopter's own Google Workload Identity Federation (WIF)
  plus Secret Manager, as in experiment 0031.
- **Review gate.** A protected default branch, with no direct push, and
  required code owner approval for `repos.yaml`, the CI configuration and
  `CODEOWNERS`.
- **Preview.** The dry run on an MR runs on the protected default branch,
  not in the MR pipeline. It reads the `repos.yaml` of the MR as data.

| ID | Statement | Result |
|----|-----------|--------|
| G1 | A broker that checks GitLab ID token claims gives `installer`/`write` only to the apply job after a merge to the default branch, for the calling project only. The token stops working when the job ends. | |
| G2a | With a protected default branch and required code owner approval, the installer token cannot merge an MR without review, and it cannot push to the default branch. | |
| G2b | A Maintainer installer token can remove the protection that stops it. A narrower token (fine-grained token, custom role, or protection at group level) cannot, and apply still completes. | |
| G3 | A preview pipeline on the protected default branch gives a dry run for each MR that changes `repos.yaml`, also for an MR from a fork. No code from the MR runs with a credential. | |
| G4 | The broker can confirm from the API, at each issuance, that the pushed commit comes from an MR that a code owner approved at its last commit. This works on GitLab Free, where GitLab does not enforce approval. | |
| G5 | With one `repos.yaml` that lists GitHub and GitLab entries, each forge applies only its own repository. The GitLab first install opens a write-back MR, and that MR does not start a loop. | |

G2a is an expected result. It is a check, not an open question. G2b
is in the table because a GitLab Maintainer has more power than the GitHub
`installer` App, which has no Administration permission (ADR 0101,
experiment 0033 Finding 9).

## Approach

### Test infrastructure

- **Groups.** Do not write the names in this repository.
  - `SANDBOX_GROUP`: a GitLab.com group on Premium. Premium is necessary for
    required code owner approval, protected environments, group service
    accounts and project access tokens on GitLab.com.
  - `SANDBOX_GROUP_FREE`: a GitLab.com group on Free, for G4.
  - `SANDBOX_HOST`: a self-managed GitLab 19.x instance. Its signing keys
    are not reachable from the internet. Experiment 0031 used one like
    this.
- **Projects in each group:**
  - `installer-target`: the project that fullsend installs to. It holds
    `repos.yaml`.
  - `installer-other`: a second project, for the foreign project check.
  - A fork of `installer-target`, owned by a separate bot user. Fullsend
    onboarding opens the first `repos.yaml` MR from a fork like this, on a
    branch with `allow_collaboration=true`.
- **Accounts:**
  - Group Owner: makes the service account and runs the setup.
  - Code owner: Maintainer, listed in `CODEOWNERS`.
  - Developer: not a code owner. Runs the attacks.
  - Fork bot: owns the fork. Not a member of the target.
- **Service account:** `fullsend-installer`, Maintainer of the group. On
  `SANDBOX_HOST`, a group service account is available on all tiers.
- **Broker.** Two variants:
  - **Mint variant.** A standalone mint (`cmd/mint`) from a local fullsend
    branch with a GitLab ID token verifier. A Cloudflare Tunnel makes it
    reachable from the runners. Record the SHA.
  - **WIF variant.** The scripts of experiment 0031: a WIF pool with the
    claim conditions, and Secret Manager that holds the root token of the
    service account. Only for G1, to compare with the mint variant.
- **CLI:** the fullsend release that agrees with the `fullsend_ref` in
  `repos.yaml`. Record the version.
- **Project settings in `installer-target`, at the start:**
  - `ci_pipeline_variables_minimum_override_role = no_one_allowed`
    (ADR 0131).
  - Default branch `main`, protected: "Allowed to push: No one",
    "Allowed to merge: Maintainers", "Code owner approval required".
  - `CODEOWNERS`: `repos.yaml`, `.gitlab-ci.yml`, `.gitlab/ci/**` and
    `CODEOWNERS` owned by the code owner.
  - MR approval settings: "Prevent approval by author", "Remove all
    approvals when commits are added", "Prevent editing approval rules in
    merge requests".
  - Protected environment `fullsend-installer`. Only the code owner may
    deploy.
  - `.gitlab-ci.yml` on `main` has three jobs: `apply` (in the
    `fullsend-installer` environment, `rules: if
    $CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH`),
    `other` (an unrelated job in the same pipeline), and `preview` (G3).
    Each job has `id_tokens: FULLSEND_ID_TOKEN: aud: <broker audience>`.

### Broker change

At the start, the mint accepts only GitHub OIDC tokens and has no GitLab
code (`internal/mintcore`, `cmd/mint`). Add to a local branch:

1. **GitLab verifier.** Read the issuer and JWKS of a configured GitLab
   instance. For an instance that the mint cannot reach, accept an uploaded
   JWKS, as experiment 0031 did.
2. **Claims.** Read `project_id`, `project_path`, `namespace_id`, `ref`,
   `ref_type`, `ref_protected`, `pipeline_source`, `user_id`,
   `user_login`, `ci_config_ref_uri`, `ci_config_sha`, `sha`,
   `environment`, `environment_protected` and `job_id`.
3. **Policy for `installer`/`write`.** All of these must be true:
   - `namespace_id` is a registered group, and `project_id` is in it.
   - `ref_type == branch` and `ref` is the default branch of the project.
     The ID token does not contain the default branch. Read it from the API.
   - `ref_protected == true`.
   - `pipeline_source == push`.
   - `ci_config_ref_uri` is
     `<project_path>//.gitlab-ci.yml@refs/heads/<default branch>`.
   - `environment == fullsend-installer` and `environment_protected == true`.
4. **Policy for `installer`/`read`.** The same group and project checks,
   `ref` is the default branch, `ref_protected == true`, and
   `pipeline_source` is `trigger` or `schedule` (G3 and the drift check).
5. **Issuance.** With the root token of the service account, create a
   project access token for the calling project only, with
   `expires_at = tomorrow`, role Maintainer for `write` and Reporter for
   `read`, and scope `api` or `read_api`. Return it. Do not store it.
6. **No foreign grants.** A request for a project that is not the calling
   project fails. The broker does not read
   `FULLSEND_FOREIGN_<ROLE>_REPOS` for `installer` (ADR 0101).

Record the lines of code changed, the configuration, and each failure mode.
Do not open a pull request to fullsend from this experiment. The results go
into a GitLab ADR that supersedes the GitLab paragraph of ADR 0101.

### Procedure

#### G1: claim binding

Request `installer`/`write` from each run below. Record the claims, the
broker decision and the reason.

| # | Run | Expected |
|---|-----|----------|
| 1 | `apply` after the merge of a reviewed MR to `main` | Token |
| 2 | `other` in the same pipeline as 1 | Refused (`environment`) |
| 3 | An MR pipeline (`merge_request_event`) | Refused (`ref_protected`, `pipeline_source`) |
| 4 | A push to a feature branch | Refused (`ref`) |
| 5 | The Developer starts "Run pipeline" on `main` (`web`) | Refused (`pipeline_source`) |
| 6 | The Developer retries the `apply` job of run 1 | Record. See below. |
| 7 | A pipeline variable `BASH_ENV` (file type) on a `web` pipeline, with the override role set to `developer` for this step only | Refused. Record if the injected code can read the ID token. |
| 8 | `apply` asks for `installer-other` | Refused (no foreign grants) |
| 9 | Change `environment_protected`: remove the protection of `fullsend-installer`, then do 1 again | Refused (`environment_protected`) |
| 10 | Do 1 on `SANDBOX_HOST` with an uploaded JWKS. Then rotate the instance signing key and do 1 again | Token, then refused until the JWKS is uploaded again |

Run 6 is the important case. A retry keeps `pipeline_source == push` and the
same commit, and `user_login` becomes the person who clicked retry. If the
broker gives a token, the run applies the same reviewed commit again. On
GitHub, a re-run of a push workflow has the same result. Record it and decide
if it is acceptable. Do not make the broker read `user_login` for this:
after a merge, `user_login` is the person who merged, not a service account,
so the `user_login` check of experiment 0031 does not apply here.

After run 1, also check:

- The token works on `installer-target` and fails on `installer-other`.
- `expires_at` is the next day.
- `DELETE /personal_access_tokens/self` at the end of the job revokes it.
  After that, a request with the token gets HTTP 401.
- Cancel a job before it revokes the token. Record what remains: the bot
  user, the token, and the expiry.
- Count the bot users that 20 issuances make and remove. Record how they
  show in the audit events and the member list.
- Repeat runs 1, 2, 3 and 5 with the WIF variant. Record the differences.

#### G2: protection against the installer token

Use four token variants. Get each from the broker after run 1 of G1.

| Variant | Token |
|---------|-------|
| a | Project access token, Maintainer, scope `api` |
| b | Fine-grained token of the service account without "Protected Branch: Update", "Member: Update" and the approval rule permissions |
| c | Custom role (Ultimate): base Developer plus admin CI/CD variables, webhooks, triggers, pipeline schedules and deploy keys. Do only if an Ultimate sandbox is available |
| d | Variant a, with protection of `main` and approval rules set at group level |

With each variant, try each action below. Record the HTTP status.

| # | Action |
|---|--------|
| 1 | Open an MR that changes `repos.yaml` |
| 2 | Approve that MR |
| 3 | Merge that MR |
| 4 | Push a commit to `main` |
| 5 | Unprotect `main` |
| 6 | Turn off "Code owner approval required" on `main` |
| 7 | Change the MR approval settings of the project |
| 8 | Change `CODEOWNERS` with a commit through the API to `main` |
| 9 | Remove the protection of the `fullsend-installer` environment |

Then remove the protection (`main` not protected, no approval required) and
do steps 1 to 4 with variant a again. This is experiment 0033 H4b for GitLab.

Then run `repos install` with variant b. Record each step that fails for
lack of a permission, and whether install gives a clear message for it.

#### G3: preview on the protected default branch

The webhook fast path of ADR 0125 starts a pipeline on `main` when an MR
event occurs. The `preview` job:

1. Reads the MR IID and project from the trigger payload, and re-reads the
   MR from the API (ADR 0125: the payload is a hint only).
2. Gets the source project and head SHA of the MR. Reads `repos.yaml` from
   the **source project** at that SHA. The source project can be a fork.
3. Gets `installer`/`read` from the broker.
4. Runs `repos install --dry-run` with the MR's file as the manifest.
5. Writes the result as an MR note with the Analyst role token, not with the
   installer token.

Steps:

| # | Case | Expected |
|---|------|----------|
| 1 | Same-project MR that changes `repos.yaml` | Correct note |
| 2 | MR from the fork, opened by the fork bot | Correct note. The file comes from the fork. |
| 3 | MR that also changes `.gitlab-ci.yml` to print all variables | The preview job runs the config of `main`. The change has no effect on it. |
| 4 | `config_base` with a remote URL outside `allowed_remote_resources` | Fails closed. No outbound request. |
| 5 | A 10 MB `repos.yaml`, and a YAML alias bomb | Fails closed with a note that a person can read |
| 6 | A manifest that names `installer-other` | The note says that apply does not write that entry here |
| 7 | Replay an old webhook delivery | Record if a second issuance occurs, and if it matters |
| 8 | Find the lowest role that `--dry-run` needs: try Reporter, then Developer, then Maintainer | Record. See below. |

For step 8: on GitLab, a list of CI/CD variables needs Maintainer, and the
API returns the **values**, not only the names, except for variables that
are masked and hidden. On GitHub, `installer`/`read` sees only the names of
secrets. Record what the dry run must read, which role gives it, and if the
token sees secret values. If only a Maintainer token works, record if
"masked and hidden" variables keep the values out of reach.

If the fast path is off (ADR 0175 relaxed mode), record what a fallback
can show: an MR job with `CI_JOB_TOKEN` only, which checks the schema and
shows the planned files, plus the last scheduled drift report.

#### G4: the broker checks the review

Add an optional check to the `installer`/`write` policy. At issuance, with
a read-only credential of its own, the broker:

1. Finds the MR of the pushed commit
   (`GET /projects/:id/repository/commits/:sha/merge_requests`).
2. Confirms the MR is merged into the default branch, and its merge commit
   or squash commit is the `sha` claim.
3. Reads the approvals of the MR. Confirms that a person in `CODEOWNERS`
   for the changed files approved, that this person is not the author, and
   that the approval is for the last commit of the MR.
4. Confirms that `main` is still protected with "Allowed to push: No one".

Run each case on `SANDBOX_GROUP_FREE` and on `SANDBOX_GROUP`:

| # | Case | Expected |
|---|------|----------|
| 1 | Code owner approves, then merge | Token |
| 2 | Merge with no approval (Free permits this) | Refused |
| 3 | Approve, push a new commit, merge | Refused |
| 4 | The author approves the MR (where the project permits it) | Refused |
| 5 | A Maintainer pushes direct to `main` | Refused (no MR) |
| 6 | Cases 1 and 2 with each merge method: merge commit, squash, fast-forward | Same as 1 and 2 |
| 7 | Unprotect `main`, then case 1 | Refused (step 4) |

Record the API calls for each issuance, and each case where the API cannot
connect a commit to its MR.

#### G5: a mixed manifest and the write-back MR

Use the GitHub sandbox of experiment 0033 and `installer-target`. Put the
same `repos.yaml` in both. It lists the GitHub repository and the GitLab
project.

| # | Step | Expected |
|---|------|----------|
| 1 | Run today's CLI with no selector and only `GH_TOKEN` | Fails, and asks for `GITLAB_TOKEN` (`docs/cli/repos.md`, "Selecting repositories") |
| 2 | Run apply on each forge with a selector for its own repository | Each forge applies only itself. No GitLab credential on GitHub, no GitHub credential on GitLab. |
| 3 | Read the dry run on each forge | It names the entries it does not apply, and why |
| 4 | Change a key on the GitLab entry only | The GitHub apply reports no change |
| 5 | First install on GitLab from the fork MR | Record the write-back MR. See below. |
| 6 | Merge the write-back MR, then merge a change to `repos.yaml` | The next apply makes no change to `repos.yaml` (experiment 0033 H3) |
| 7 | Try to merge the write-back MR with the installer token | Refused (G2a) |

For step 5, the first `repos.yaml` comes from an MR from the fork. Record
which way the write-back works:

- **Push to the fork branch.** `allow_collaboration` lets members who can
  merge into the target push to the source branch. Does the service account
  count? Does the push start a new preview, and does it reset approvals?
- **A separate write-back MR.** From a branch of the target, after the first
  MR merges. Record the failed apply between the two merges (experiment 0033
  Finding 4).

### Clean up

- Remove the broker, the tunnel and the WIF pool. Delete the root token of
  the service account.
- Revoke every project access token and delete every bot user that the
  broker made. Use the counts from G1 to confirm that nothing remains.
- Delete the fork, the drift issues, the MRs and the protected environment.
- Put back any project setting that G1 step 7 changed.
- Do not commit tokens, group names, user names, project IDs or JWKS files.

## Results

(Fill in as the experiment progresses.)

### G1

### G2

### G3

### G4

### G5

## Conclusion

(Fill in when the experiment ends. Name the changes to make in a GitLab ADR
that supersedes the GitLab paragraph of ADR 0101, and say which of #10170,
#10279 and #10321 each change closes.)

## Not covered

- GitLab Dedicated.
- Self-managed versions before 19.4. They can lack some ID token claims
  (experiment 0031).
- A Maintainer who can change `.gitlab-ci.yml` on `main` or set a project
  or group `BASH_ENV` variable. This person is inside the trust boundary
  (experiment 0031). Required code owner approval on `.gitlab-ci.yml` makes
  such a change reviewed, but it does not stop a Maintainer who sets a
  variable.
- A central manifest project that applies to other projects. ADR 0101 makes
  this a non-goal for automated apply.
- Forgejo.
