# adm-list-notify

Posts a message to a RISC-V Groups.io mailing list whenever a new issue (and, optionally, a new pull request)
is opened in a GitHub repository.
One shared workflow serves every group; each repository only needs a small caller file and one secret.

**Want this for your group?** Email [help@riscv.org](mailto:help@riscv.org) with the GitHub repository
and the mailing list. RISC-V staff do the setup.

## What the list receives

- **From:** `RISC-V GitHub` (shown by Groups.io as an *Integration* post)
- **Subject:** `[GITHUB ISSUE OPENED]: #<n>, <title>` or `[GITHUB PR OPENED]: #<n>, <title>`
- **Body:** the issue or PR title (linked to GitHub), one line `#<n> in <repo> by @<author>` (repo and author
  linked), then the issue or PR text. HTML with a plain-text alternative; long text is truncated.
- Only **newly opened issues**, plus **newly opened pull requests** if the group asks for them. Draft PRs
  are sent when they are marked ready for review. Comments, reviews and edits stay on GitHub.
- **Automation is not posted:** issues and PRs opened by bots (Dependabot, GitHub Actions), by the
  template-sync account `riscv-tech-admin`, or from `gitbot/` and `dependabot/` branches are skipped.
  A repo can skip more logins with `with: skip_authors: "login1, login2"` in its caller workflow.

## Architecture

```mermaid
flowchart LR
  subgraph GH["GitHub (riscv, riscv-non-isa, riscv-software-src, riscv-admin orgs)"]
    R["Group repository<br/>.github/workflows/notify-list.yml<br/>secret LIST_NOTIFY_EMAIL"]
    W["riscv-admin/adm-list-notify<br/>notify.yml @v1 (shared)"]
    R -- "uses" --> W
  end
  subgraph AWS["RISC-V International AWS account (us-east-1)"]
    STS["AWS IAM role<br/>(GitHub OIDC trust)"]
    SES["Amazon SES<br/>noreply@riscv.org"]
  end
  subgraph GIO["Groups.io (lists.riscv.org)"]
    I["Email Integration address<br/>of the group"]
    L["Group mailing list<br/>(optional moderation)"]
    I --> L
  end
  W -- "short-lived OIDC token" --> STS
  STS -- "temporary credentials:<br/>ses:SendEmail only" --> W
  W -- "SendEmail" --> SES
  SES -- "email" --> I
```

## Sequence

```mermaid
sequenceDiagram
  actor U as Issue author
  participant R as Group repo (notify-list.yml)
  participant W as Shared workflow (notify.yml @v1)
  participant A as AWS IAM
  participant S as Amazon SES
  participant G as Groups.io integration
  participant L as Mailing list

  U->>R: Opens an issue
  R->>W: Calls shared workflow with secret LIST_NOTIFY_EMAIL
  W->>W: Check the address is @lists.riscv.org
  W->>A: Exchange GitHub OIDC token for AWS credentials
  A-->>W: Temporary credentials (send email only)
  W->>W: Build subject and body from the issue (issue text treated as data)
  W->>S: SendEmail from noreply@riscv.org to the integration address
  S->>G: Deliver email
  G->>L: Post to the list (after moderator approval, if moderated)
```

## Security

- **No stored keys.** The workflow gets short-lived AWS credentials through GitHub's OIDC token.
- **Least privilege.** The credentials can only send email from `noreply@riscv.org` to `@lists.riscv.org`
  addresses, and only RISC-V International workflows running this shared workflow can obtain them.
- **Untrusted input.** Issue and PR title and text are HTML-escaped and handled as data; they are never run as code.
- **Pull requests.** The PR trigger is `pull_request_target`, so PRs from forks can send. The workflow never
  checks out or runs code from the PR; it only reads the event's title and text. Since 2026-12-02 GitHub
  blocks `pull_request_target` in public repos unless an Actions event policy allows it, so each org has one
  policy, `adm-list-notify: allow pull_request_target`, that allows it only for
  `.github/workflows/notify-list.yml` and only in the repos that send pull requests. Without it, PR runs end
  in `startup_failure` with no jobs.
- **Secrets.** Each list's address is the repo secret `LIST_NOTIFY_EMAIL`; the AWS role is the organization
  secret `LIST_NOTIFY_AWS_ROLE`. The AWS configuration is kept privately by RISC-V staff.
- **Change control.** `main` and the release tags are protected. Maintainer: Rafael Sene (@rpsene).

## Setup for a new group (RISC-V staff)

Requests arrive at help@riscv.org with the repository and the list.

Prerequisite (once per GitHub org): the org secret `LIST_NOTIFY_AWS_ROLE` must exist. It is already set
in riscv, riscv-non-isa, riscv-software-src and riscv-admin; for any other org, ask the maintainer.

1. **Groups.io** (as group owner): *Admin → Integrations → + Email Integrations*. Create the receive-only
   address. Turn moderation on for the integration while the group gets used to it (optional).
2. **GitHub** (needs admin on the repo), from a clone of this repo:

   ```bash
   ./onboard.sh <owner>/<repo> <integration-address>@lists.riscv.org          # issues only
   ./onboard.sh --prs <owner>/<repo> <integration-address>@lists.riscv.org    # issues and pull requests
   ```

   This sets the repo secret `LIST_NOTIFY_EMAIL` and opens a PR adding `.github/workflows/notify-list.yml`
   (from `templates/notify-list.yml` or `templates/notify-list-prs.yml`). With `--prs` it also adds the repo
   to the org's Actions policy that allows `pull_request_target` (creating the policy if the org has none).
   That step needs an org owner's token; if it fails, an org owner adds the repo under *Org settings →
   Actions → Policies*.
   Wait for the repo's checks and merge the PR.
3. **Test:** open an issue titled `Test: notifications (please ignore)`, check that it reaches the list
   (or the pending queue), then close the issue. With `--prs`, do the same with a test pull request.
4. Reply to the requester on the help@ ticket.

To change the target list, re-run `onboard.sh` with the new address (it only updates the secret).
To add pull requests to a repo that already sends issues, run `onboard.sh --prs` with the same address: it
opens a PR that adds the `pull_request_target` trigger to the existing file, and adds the repo to the org
policy.
To stop notifications, delete `notify-list.yml` from the group's repo.

## Changing the shared workflow

Changes to `notify.yml` reach every connected repo. Callers pin `@v1`: move the `v1` tag only for
compatible changes, and publish `v2` for breaking ones. Test locally by running the `Send the email` step's
script against a sample event file with `aws sesv2` replaced by `echo`.
