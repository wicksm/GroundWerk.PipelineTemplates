# GroundWerk.PipelineTemplates

GroundWerk.PipelineTemplates holds the Azure Pipelines templates that the project's pipelines extend, so every pipeline builds, scans and gates code the same way (CICD-1). A pipeline pins a release tag of this repo, such as v1.0.0, so a change here reaches a pipeline only through a PR that moves it to a new tag, which Renovate opens in each repo once the tag is pushed (CICD-17).

## Templates

- `stages/ci.yml`: the ci stage, which opens every run (CICD-3). One container job on a Microsoft-hosted agent, in the image the pipeline names, scans the commits for secrets with gitleaks, then runs the repo's build.cs inside SonarQube Cloud's analysis. In a PR build, a failed quality gate fails the job. A repo that ships NuGet packages sets `packageFeed` to its feed's URL and `feedConnection` to the Azure DevOps service connection that pushes to it, whose identity needs the feed's Feed Publisher role. A repo whose feed connection has a Required template check also sets `feedConnectionTemplateRefs` to the refs of this template that the check allows, such as refs/tags/v3.1.0, separated by spaces, and names the pipeline's repository resource for this repo `templates`: each build then fails at an early step if the pipeline extends this template at a ref that isn't one of them, so the PR that moves the pin fails rather than the next release. A build that sets `packageFeed` without `feedConnection` fails at its first step. Only the build of a version tag such as v1.2.0 pushes, as that version, without a second analysis, and only if the tag is on main: a PR build and a build of main push nothing. A second job pushes the packages, and it's the only one that signs in to Azure Artifacts, as the repo's feed connection rather than the build service, which is a Reader on the feed, so the repo's build.cs and tests never run with that sign-in in their environment. A tag on any other commit fails its build before the repo's code runs, so it releases nothing (CICD-13). Each build then checks the repo's packages against the minimum versions in variable group minimum-versions, which GroundWerk's infra/azdo/minimum-versions.tf sets: a package below its minimum warns until the minimum's deadline and fails the build from that day on, in UTC (CICD-17).

## Releasing

Change a template through a PR into main. Once it merges, tag the merge commit with the next version, such as v1.1.0, and push the tag: a new major version when a pipeline has to change to use it, such as a new parameter without a default. v3.0.0 is a major version because a repo that pushes packages now passes `feedConnection`, and v3.1.0 is a minor version, since its new parameter, `feedConnectionTemplateRefs`, has a default. A repo whose feed connection's Required template check lists this template's tags needs each new tag added to that check before it moves its pin, and a repo that passes `feedConnectionTemplateRefs` fails its PR build until then. Never move or delete a tag, since pipelines pin them.

## Part of GroundWerk

GroundWerk.PipelineTemplates is one of GroundWerk's three repos, with GroundWerk and GroundWerk.InnerSource, and GroundWerk's README says what the kit is and how to start. The repos live in Azure DevOps, and this copy on GitHub is a read-only mirror of main and the tags (docs/adr/0013 in the GroundWerk repo), so a pull request opened on GitHub isn't merged.

## License

MIT, as LICENSE says.
