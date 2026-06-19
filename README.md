# committer

A tiny, single-page tool for **salted hash commitments** — seal a statement now, reveal it later, and let anyone verify you couldn't have changed your answer.

- **Seal**: hash `SHA-256( utf8(statement) || salt )`, publish the hash `H` today.
- **Open & verify**: reveal the statement and salt; anyone can recompute `H` to confirm the match.

Runs entirely in the browser — nothing is sent anywhere.

Live: https://scolear.github.io/committer/
