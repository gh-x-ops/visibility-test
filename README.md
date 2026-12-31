# Repo visibility

Runs the shared workflows in [gh-x-ops/visibility](https://github.com/gh-x-ops/visibility) for one GitHub App.

1. Run **List public repos**. It saves the public repos to `index/<installation ID>.json`.
2. Review those files. To keep a repo public, delete its entry.
3. Run **Make repos private**. There is no dry run.
4. Run **Verify repos private**. It reads the index and reports each listed repo as `fork`, `private`, or `public`.
5. **Make repos public** brings back what step 3 hid.

A rerun keeps the current summary and embeds the earlier attempts, with links to their logs.

Keep this repo private. Its git history names repos that were public and are now private.
