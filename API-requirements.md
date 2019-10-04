# API requirements
`deletable-branches` should print remote tracking branches that satisfy a set of non-mutually exclusive tests.

`--squashed-patches`: Only print branches whose diffs (per `git cherry` when compared to `git merge-base master`) are included in `master`.

`--merged-prs`: Only print a branch if its name matches the ref of a merged PR that includes its head commit.

`--no-open-prs`: Only print a branch if its name does not match the ref of an open PR.

## Design decision: remotes only
We are only dealing with remote tracking branches.

## Design decision: include origin prefix in the printout

## Decorating branches with PR status
This isn't really possible, since a refname could match an open PR and a merged PR, for example.