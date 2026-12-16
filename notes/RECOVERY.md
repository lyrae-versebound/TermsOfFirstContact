# Recovering a release

The [recovery workflow](../.github/workflows/recovery.yml) runs on pushes and on manual request. It bundles this repository’s fetched Git history, verifies the bundle, clones it into a clean mirror, and checks that the triggering commit is present. It uses read-only repository access. No credentials from other projects are needed.

Open [recovery runs](https://github.com/lyrae-versebound/TermsOfFirstContact/actions/workflows/recovery.yml). Choose a successful run for the desired commit and download its artifact while it is available. Extract it in an empty directory.

```sh
sha256sum -c SHA256SUMS
git clone --mirror TermsOfFirstContact.bundle recovered.git
git -C recovered.git fsck --full
git -C recovered.git cat-file -e "$(cat commit.txt)^{commit}"
git -C recovered.git worktree add --detach ../reading-copy "$(cat commit.txt)"
```

Inspect the recovered working tree before choosing what to restore. This procedure leaves the remote repository alone. Branch tips from the checkout may appear under `refs/remotes/origin/`.

The artifact expires after at most 90 days. It is hosted with the project and contains Git data only. A permanent off-site mirror, issues, account settings and credentials are outside this snapshot. Never put private material in the repository or its recovery files.
