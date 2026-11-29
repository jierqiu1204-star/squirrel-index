# Squirrel GitSkills index

Prebuilt fingerprint snapshots for Squirrel's skill-origin lookup. The published site serves `latest.json` and its versioned gzip shards over HTTPS.

- Pages endpoint: https://jierqiu1204-star.github.io/squirrel-index/
- Source data: [GitSkills](https://huggingface.co/datasets/mvaccargiu/gitskills), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Each full snapshot is archived as a GitHub release asset with a SHA-256 checksum. Publishing a snapshot release deploys the matching artifact to Pages. The Pages workflow can also be run manually with a snapshot release tag to redeploy it.
