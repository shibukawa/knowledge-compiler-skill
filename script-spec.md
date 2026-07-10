# scripts

## compile

* .knowledge 内のconceptを読み、検索索引・表・グラフ・リンク検査・schema検証をまとめて実行

## search

* compile済みindexからconcept検索
* option
  * `--type [タイプ]`
  * `--tag [タグ]`
  * `--status draft|ready|stable`
  * `--linked-to ID`　指定conceptへのリンク
  * `--depends-on ID`　依存先
  * `--orphan` 孤立concept
  * `--limit N` 件数
  * `--format brief|full|json` 出力形式

## show

* 特定conceptをAI向け/人間向けに表示
* option
  * --scope N: スコープ
  * --related: 関連conceptを表示
  * --reverse: 逆参照も表示
  * --graph: グラフ形式で表示
  * --format human|ai|json: 表示形式
  * --sections LIST: 表示セクション指定
  * --max-related N: 関連concept数上限

## export

* 関連concept群をAI投入・レビュー・チケット用に束ねる
* option
  * --scope N: スコープ
  * --include TYPE: 含める種別
  * --exclude TYPE: 除外する種別
  * --max-concepts N: 上限
  * --format markdown|json|yaml: 出力形式
  * --output FILE: ファイル出力
  * --compact: AI向け圧縮
  * --ticket ID: チケット向け出力
  * --changed-since REF: 差分範囲出力

はい、その要件は Skill Creator 指示にかなり重要です。追加するなら、この章を入れると良さそうです。

## Script Implementation Requirements
The Python scripts must not hard-code concept types, categories, roles, enum values, or validation rules.
All configurable metadata must be loaded from `.knowledge/_schema/`.
Required schema files:
```text
.knowledge/_schema/types.yaml
.knowledge/_schema/categories.yaml
.knowledge/_schema/enums.yaml
```
The implementation must allow users to customize types later by editing .knowledge/_schema/types.yaml.

For example, if a user adds:

```
types:
  report:
    category: interface
    default_role: supporting
```

then id: report:monthly-sales and type: report should become valid after compile.

Compile behavior

concept compile should:

* Load .knowledge/_schema/*.yaml
* Parse all .knowledge/**/*.md files except _schema and .cache
* Extract frontmatter
* Validate required frontmatter:
    * id
    * type
    * title
* Validate id format:
    * type:name
* Validate id prefix equals type
* Validate type exists in loaded schema
* Extract all type:id references from body text
* Resolve references against known concepts
* Emit cache files under .knowledge/.cache/

Generated cache may be larger than the source .knowledge documents.

This is acceptable because .knowledge is optimized for source context efficiency, while .cache is optimized for tool execution.

Cache outputs

Generate at least:

.knowledge/.cache/concepts.jsonl
.knowledge/.cache/relations.jsonl
.knowledge/.cache/index.jsonl

Optional:

.knowledge/.cache/concepts.duckdb

Cache format

concepts.jsonl should include expanded metadata derived from schema.

Example:

{"id":"api:access-check","type":"api","category":"interface","role":"supporting","title":"Access Check API","path":".knowledge/api/access-check.md"}

relations.jsonl should include derived references.

Example:

{"source":"api:access-check","target":"data:access-check-request","target_type":"data","target_category":"structure","context":"body","path":".knowledge/api/access-check.md"}

index.jsonl may contain larger denormalized records for search/show/export.

DuckDB support

If DuckDB is available, use it for search/show/export acceleration.

If DuckDB is not available, fall back to pure Python JSONL processing.

The tool must work without DuckDB.

DuckDB is optional acceleration, not a required dependency.

Dependency policy

The skill should be self-contained and work without network access after installation.

Bundle or vendor required pure-Python dependencies inside the skill.

Use:

* pyyaml-pure for YAML parsing
* fastjsonschema for JSON Schema validation

Do not require pip install at runtime.

Do not require internet access at runtime.

Do not require native extensions.

If a dependency is unavailable, the script should fail with a clear message explaining which vendored dependency is missing.

YAML parsing

Use pyyaml-pure to parse:

* .knowledge/_schema/*.yaml
* YAML frontmatter
* YAML code fences when needed

JSON Schema validation

Use fastjsonschema for validating:

* concept frontmatter
* schema files
* generated cache records if useful

Validation rules should be generated from loaded .knowledge/_schema/ definitions where possible.

Do not hard-code the 16 default types in Python logic.

The default 16 types may be shipped as starter schema files, but the script must treat them as data.

Search behavior

concept search should read from compiled cache.

It should not repeatedly parse all Markdown files unless cache is missing or stale.

If cache is missing, print a message suggesting:

concept compile

Optionally support --auto-compile.

Show/export behavior

concept show and concept export should read from compiled cache.

They should use:

* concept metadata
* derived relations
* type metadata from cache
* default role/category from schema

They should not re-parse all .knowledge files repeatedly.

Important design principle

.knowledge source files are intentionally small and context-efficient.

The compiled cache can be verbose.

Source is for LLM context efficiency.

Cache is for deterministic tool execution.
