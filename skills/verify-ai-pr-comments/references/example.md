# Review a CSV export PR

A fictional reporting CLI adds CSV export. Two bots report that exporting zero rows produces an empty file instead of a header. A third says cancelling an export can leave a file behind.

1. Group the two header reports. Run the CLI with an empty fixture and check the file contents. If the header is missing, fix the writer and test that empty exports include a header and nonempty exports still include their rows.
2. Trace cancellation at the current PR head. If the prompt runs before the file is opened, confirm that cancelling creates no file. Cite the call order and the check when marking the claim a false positive.
3. Report the missing header once and link both comments. With authorization to update GitHub, reply with the published fix and verification. Resolve the fix threads once the current head includes the fix and the relevant checks pass.
