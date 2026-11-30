# kestrel-canary

Synthetic test repo for Kestrel Build's end-to-end canary. Every few hours Kestrel's relay opens a
ticket here, an agent updates `canary/last-run.txt`, the change goes through review and the merge gate,
and the relay reads the file back. Nothing here ships anywhere. Please don't open issues or PRs by hand.
