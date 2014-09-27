
## Selection Behavior

When strategies are being selected:

1. Return false, if the project's `release.stage` property isn't set to one listed in the strategy's `stages` property.
1. Return false, if the repo has uncommitted changes and the strategy has `allowDirtyRepo` to be set to `false`.
1. Return false, if the current branch is behind its tracked counterpart and the strategy has `allowBranchBehind` set to `false`.
1. Return true.

## Inference Behavior

When a version is inferred:

1. Get the scope specified in the `release.scope` property of the project, if set.
1. Get the stage specified in the `release.stage` property of the project, if set. If it's not set, default to the first stage in the configured `SortedSet`. The first will be the one with the lowest precedence according to SemVer.
1. Determine the "nearest" version by looking at the commit logs of each tagged version to the current HEAD in the repository. The tag with the shortest commit log will be considered the nearest "any" version. The nearest "normal" is the tag corresponding to a "normal" version with the shortest commit log.
1. Next the configured partial strategies will be applied in normal, pre-release, and build metadata order.
1. If the strategy enforces version precedence the inferred version will be compared against the nearest "any" version. If the inferred version is less than the nearest any, an exception will be thrown.
1. The inferred version will be returned.