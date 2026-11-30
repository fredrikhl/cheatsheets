# Github

## Check out PRs

```bash
# list pull requests
git ls-remote <remote> refs/pull/*/head
```

```bash
# auto-fetch pull requests
git config --add remote.<remote>.fetch "+refs/pull/*/head:refs/remotes/origin/pr/*"
```

```bash
# fetch and checkout a PR
git fetch <remote> pull/<id>/head
git checkout FETCH_HEAD
```


## Search terms

### PR and Issue filters

- `is:pr` 
- `is:open`
- `review:required`
- `archived:<bool>`
- `draft:<bool>`

### Location/owner filters

- `org:<foo>`
- `repo:<bar>`
- `user:<baz>`

The `user` filter doesn't seem to work in combination with `repo` for code
searches.
