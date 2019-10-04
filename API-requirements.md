# API requirements
`deletable-branches` should print remote tracking branches that satisfy a set of non-mutually exclusive tests.

`--squashed-patches`: Only print branches 

## Design decision: remotes only
We are only dealing with remote tracking branches.

## Design decision: include origin prefix in the printout