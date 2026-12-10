# Excluded Tags

Prowler can leave out of its results the resources that carry specific tags (AWS, Azure) or labels (GCP). Use the `--excluded-tags` flag followed by one or more tags separated by spaces:

```console
prowler aws --excluded-tags Environment=sandbox prowler-ignore
prowler azure --excluded-tags Environment=sandbox
prowler gcp --excluded-tags env=sandbox
```

Each tag can be written as:

- `Key=Value`: matches resources whose tag `Key` has exactly the value `Value`.
- `Key`: matches resources that have the tag `Key`, whatever its value.

A resource is excluded when it carries **any** of the given tags. Prowler still scans the resource, but it doesn't report its findings, so they don't appear in any output or in the summary.

???+ note
    `--excluded-tags` is available for the AWS, Azure and GCP providers.

## How it works

A finding is excluded in either of two cases:

- **The tags Prowler collected for its resource match.** Most AWS checks collect resource tags, and this needs no extra permission.
- **The provider lookup found its resource.** Before running the checks, Prowler asks each cloud which resources carry the tags. This also covers checks that don't collect tags, which is the case for most Azure and GCP checks.

| Provider | API | How findings are matched |
|---|---|---|
| AWS | Resource Groups Tagging API (`GetResources`) in every audited region | Resource ARN |
| Azure | Azure Resource Manager (`Resources - List` with a `tagName`/`tagValue` filter) in every audited subscription | Resource ID, ignoring case. Child resources of a tagged resource are excluded too |
| GCP | Cloud Asset Inventory (`searchAllResources` with a `labels.<key>` query) in every audited project | Numeric ID, short name or full resource name, within the same project |

## Required permissions

| Provider | Permission |
|---|---|
| AWS | `tag:GetResources` (optional: without it, Prowler logs a warning and only uses the tags collected for each resource) |
| Azure | `Microsoft.Resources/subscriptions/resources/read` (included in `Reader`) |
| GCP | `cloudasset.assets.searchAllResources` (included in `roles/cloudasset.viewer`), and the Cloud Asset API enabled |

If a lookup fails, for example because a permission is missing, Prowler logs the error and only excludes findings whose collected tags match.

## Considerations

- Tag keys and values are case-sensitive, except that Azure compares tag names without regard to case.
- Only resources returned by each cloud's API can be excluded. For example, the AWS Resource Groups Tagging API doesn't return every resource type.
- Checks that don't belong to one resource, such as account-level settings, are never excluded.
- Tags are not inherited. On Azure, a tag on a resource group doesn't exclude the resources inside it. On GCP, a label on a project doesn't exclude the resources inside it.
- In GCP, two resources of different types with the same short name in the same project can't be told apart. If one is labelled, findings for both are excluded.
- To keep the findings but mark them as muted instead, use the [Mutelist](mutelist.md) with `Tags`. On AWS, `--excluded-tags` can be combined with `--resource-tags`.
