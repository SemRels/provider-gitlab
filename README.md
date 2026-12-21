# provider-gitlab

[![Latest Release](https://img.shields.io/github/v/release/SemRels/provider-gitlab?label=version&color=blue)](https://github.com/SemRels/provider-gitlab/releases/latest)
[![CI](https://github.com/SemRels/provider-gitlab/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/provider-gitlab/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/provider-gitlab)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/provider-gitlab/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/provider-gitlab)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/provider-gitlab)](https://api.reuse.software/info/github.com/SemRels/provider-gitlab)

Publishes the semrel release to GitLab.

This plugin is distributed as the standalone Go binary
`semrel-plugin-provider-gitlab`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/provider-gitlab
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/provider-gitlab/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/provider-gitlab:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/provider-gitlab:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/provider-gitlab/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/provider-gitlab"
    phase: release
    args:
      token: "${GITLAB_TOKEN}"
      base_url: "https://gitlab.com"
      project_id: "12345"
      milestone: "v{{ .Version }}"
      assets: "dist/*.tar.gz,dist/*.zip,dist/*.sbom.json,dist/*.sig"
      comment_on_mrs: "true"
```

When running in GitLab CI, the plugin can authenticate with `CI_JOB_TOKEN` by
sending a `JOB-TOKEN` header instead of `PRIVATE-TOKEN`. If both a private token
and a job token are available, the private token still takes precedence.

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `token` | `SEMREL_PLUGIN_TOKEN` | Optional | GitLab private token sent as the `PRIVATE-TOKEN` header. Takes precedence over job-token auth. | None |
| `job_token` | `SEMREL_PLUGIN_JOB_TOKEN` | Optional | Explicit GitLab job token sent as the `JOB-TOKEN` header when no private token is configured. | None |
| `use_job_token` | `SEMREL_PLUGIN_USE_JOB_TOKEN` | Optional | Set to `true` to opt into job-token auth in CI; the plugin then uses `SEMREL_PLUGIN_JOB_TOKEN` or falls back to `CI_JOB_TOKEN` if present. | `false` |
| `trigger_pipeline` | `SEMREL_PLUGIN_TRIGGER_PIPELINE` | Optional | Explicitly trigger a pipeline for the release tag after publishing the release and its assets, using `job_token` or `CI_JOB_TOKEN`. | `false` |
| `base_url` | `SEMREL_PLUGIN_BASE_URL` | Optional | Base URL of the GitLab instance. | https://gitlab.com |
| `project_id` | `SEMREL_PLUGIN_PROJECT_ID` | Optional | GitLab project ID. Defaults from the git remote when available. | Derived from git remote |
| `milestone` | `SEMREL_PLUGIN_MILESTONE` | Optional | Milestone name to associate with the release. | None |
| `assets` | `SEMREL_PLUGIN_ASSETS` | Optional | Comma-separated file paths or glob patterns. Matching files are uploaded and linked from the release. Every pattern must match; upload failures fail the plugin. | None |
| `comment_on_mrs` | `SEMREL_PLUGIN_COMMENT_ON_MRS` | Optional | Comment on merge requests associated with commits in the release. Defaults to true; set to `false` to disable. The token needs API access to read commits and create merge request notes. | true |

Authentication precedence:

1. `SEMREL_PLUGIN_TOKEN` → `PRIVATE-TOKEN`
2. `SEMREL_PLUGIN_JOB_TOKEN` or `SEMREL_PLUGIN_USE_JOB_TOKEN=true` with
   `CI_JOB_TOKEN` → `JOB-TOKEN`
3. `CI_JOB_TOKEN` → `JOB-TOKEN`

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_CHANGELOG` | Generated changelog text for the release. |
| `SEMREL_BRANCH` | Git branch associated with the current release run. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Release merge requests (release-PR mode)

When semrel runs with `release_pr.enabled: true`, `semrel release-pr` asks this
provider to maintain one rolling release merge request instead of creating a
release. semrel sets `SEMREL_OPERATION` (`upsert-pull-request` or
`close-pull-request`) and the `SEMREL_PR_*` variables from
[`semrel-api/pullrequest`](https://github.com/SemRels/semrel-api/tree/main/pullrequest).
The provider then:

- finds the open MR for `SEMREL_PR_HEAD` → `SEMREL_PR_BASE`
  (`GET /projects/:id/merge_requests?state=opened&source_branch=…&target_branch=…`);
- creates it (`POST`, with `remove_source_branch=true`, labels, and a `Draft: `
  title prefix when `SEMREL_PR_DRAFT=true`), or updates title, description and
  missing labels (`PUT`, `add_labels`) only when something changed, keeping the
  MR's current draft state;
- closes it for `close-pull-request` (`state_event=close`), after posting
  `SEMREL_PR_COMMENT` as a note if one is set;
- prints
  `semrel_pull_request={"action":"created|updated|unchanged|closed|none","number":<iid>,"url":"…"}`
  on stdout.

`CI_JOB_TOKEN` cannot create or update merge requests. Set `token` (or
`GITLAB_TOKEN`) to a project or group access token with `api` scope. With
`SEMREL_DRY_RUN=true` the provider only reads.

## Example behavior

The plugin creates a GitLab release entry for the current tag, uses the
generated changelog as its description, and can link a milestone. Files matched
by `SEMREL_PLUGIN_ASSETS` are uploaded and attached as release links. A missing
match or failed upload returns an error. By default it posts an idempotent
release note to associated merge requests. Set `SEMREL_PLUGIN_COMMENT_ON_MRS` to
`false` to disable notes.

### Triggering a tag pipeline in GitLab CI

Tags pushed with `CI_JOB_TOKEN` do not automatically start pipelines. Opt in to
explicitly trigger one:

```yaml
plugins:
  - uses: "@semrel/provider-gitlab"
    phase: release
    args:
      use_job_token: "true"
      trigger_pipeline: "true"
```

The plugin sends `POST /api/v4/projects/:id/trigger/pipeline` to the configured
`base_url` and `project_id` (falling back to `CI_PROJECT_ID`), using the release
tag as `ref`. Authentication uses `job_token`, falling back to `CI_JOB_TOKEN`,
even if a private token is used to publish the release. A job token is required
when triggering is enabled; no additional access token is needed.

The resulting pipeline has `CI_PIPELINE_SOURCE=pipeline`, not `push`, so ensure
your GitLab `workflow:rules` and job rules permit that source. GitLab job-token
permissions and any applicable allowlist must permit the request. See the
[pipeline triggers
API](https://docs.gitlab.com/api/pipeline_triggers/#trigger-a-pipeline-with-a-token).

Triggering is disabled by default. Dry-run reports the intended trigger without
making API requests and does not require a token. Failed release creation or
asset publication skips the trigger. A failed trigger fails the plugin, but the
published release remains; retries are not automatically deduplicated.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/providers/provider-gitlab/
