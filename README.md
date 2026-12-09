# AI-Fi Persistence Layer

This archive documents the database role in AI-Fi’s eight-node reconstruction plan. The plan assigns the persistence host a database restore and points to a SQL dump and a setup script.

[Read the database restoration section](RECONSTRUCTION.md#4-persistence-layer-database)

### What a restore needs

| Artifact | Purpose | Availability in this archive |
| --- | --- | --- |
| `RECONSTRUCTION.md` | Describes the original restore sequence and related repositories. | Included |
| `aifi_dump.sql` | Database contents named by the sequence. | External prerequisite |
| `setup-db-node.sh` | Node setup script mentioned by the guide. | External prerequisite |

### Inspect the restore inputs

List the tracked paths in a clone. This check reads the file inventory and does not connect to a database.

```sh
git ls-files -- RECONSTRUCTION.md aifi_dump.sql setup-db-node.sh
```

Only `RECONSTRUCTION.md` appears in the documented revision. Schema compatibility, backup provenance and the result of a restore must be established with the actual database artifacts.
