# zelom

zelom checks Prisma schema files for relations missing the `@relation` fields or an index on the foreign key.

## Why
On MySQL with relationMode prisma, foreign keys are not created, so queries on relation fields scan the table. Missing indexes appear only under real data volumes. The check lists each scalar relation field without `@@index`.

## Install
```sh
pnpm add -D zelom
```

## Usage
```sh
zelom prisma/schema.prisma
zelom --mode prisma schema.prisma
```
```javascript
import { unindexedRelations } from "zelom";

const report = await unindexedRelations("prisma/schema.prisma");
process.exitCode = report.findings.length ? 1 : 0;
```
A non-zero exit from zelom means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `zelom prisma/schema.prisma` that catches the mistake shows:
```
schema.prisma:44  Comment.postId is a relation scalar with no @@index (relationMode = "prisma")
```

## Options
| Flag | What it does |
|---|---|
| `--mode NAME` | relation mode to assume |
| `--json` | output findings as JSON |
| `--all` | check relation indexes in foreignKeys mode too |

## In CI
zelom works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, zelom gives the same answer on a laptop and on a build server.
```yaml
- name: zelom
  run: zelom prisma/schema.prisma
```

## Configuration
Defaults can live in a `.zelomrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "mode": "prisma",
  "json": true,
  "all": true
}
```

## Limits
It reads the schema only. Indexes created by raw SQL migrations are not seen.
