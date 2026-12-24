# Writing memory safely

1. Determine whether a persistent memory change is actually needed. Answer-only requests need no write. Distinguish a direct request to save the owner's exact non-sensitive wording from a proposed or rephrased entry; the latter needs explicit approval. For changes to profile, goals, permissions, rules, or modules, show the exact proposed diff and ask. A request for one change does not authorize others.
2. Verify the private destination. Pin current HEAD and read relevant files from the same immutable revision; if offline, label the proposal and do not claim it was persisted.
3. Prepare the smallest edit in a dedicated clean checkout/worktree or separate write branch based on the pinned revision. List exact allowed paths. Do not stage the whole repository, reuse a shared dirty index, overwrite unrelated files or discard others' changes. Inspect all staged paths and content, then verify the commit's parent and tree.
4. Publish only the verified change via an authorized ordinary non-force fast-forward. Before advancing the canonical branch, compare its head to the base. Use an expected-head guard where supported; do not assume that a pre-check is atomic. If the head changed, preserve both versions and reconsider the change against the new revision; never force, bypass a refusal or blindly merge/retry.
5. Read changed files back from the actual accepted commit. Report the path, revision and whether the write is verified. If access is read-only, provide a copyable diff for the owner to apply privately; don't claim success.
6. For a local file instance, use an owner-approved snapshot/backup and check for concurrent edits. Never upload it just to obtain convenient tooling.

Work with only the approved scope. Uncertain permissions, non-private storage, missing prerequisites or conflict = stop and ask. No background task or new access is created by this protocol. Keep an independent backup and avoid force-push or history deletion.
