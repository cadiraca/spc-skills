# spc-skills

A curated repository of SAP S/4HANA 2025 process skills, structured for the
SPC (Skill Package Consumer) importer. The importer discovers skill folders via
`packages/knowledge/registry/parser.ts` + `discoverSkillFolders` and uses the
`identifier` field in each `SKILL.md` frontmatter (or, as a fallback, the
folder path) as the canonical skill identifier.

## Repository Layout

```
spc-skills/
└── skills/
    └── s4hana/
        └── 2025/
            ├── fi-financial-accounting/
            ├── mm-materials-management/
            ├── sd-sales-distribution/
            └── pp-production-planning/
```

Each skill folder follows the agent-native convention:

```
<skill-folder>/
├── SKILL.md                # required, with YAML frontmatter
├── sections/               # required for any skill with depth > 1
│   ├── 01-overview.md
│   ├── 02-process-steps.md
│   └── 03-key-transactions.md
├── examples/               # optional supporting files
└── metadata.yaml           # optional, supplementary metadata
```

## Available Skills

| Identifier                  | Name                              | Layer                | Priority |
| --------------------------- | --------------------------------- | -------------------- | -------- |
| `fi-financial-accounting`   | Financial Accounting (FI)         | SAP_PRODUCT_VERSION  | 10       |
| `mm-materials-management`   | Materials Management (MM)         | SAP_PRODUCT_VERSION  | 20       |
| `sd-sales-distribution`     | Sales & Distribution (SD)         | SAP_PRODUCT_VERSION  | 30       |
| `pp-production-planning`    | Production Planning (PP)          | SAP_PRODUCT_VERSION  | 40       |

Lower priority values resolve first; FI sits at the top because every other
logistics process eventually posts to it.

## Frontmatter Schema

Every `SKILL.md` MUST start with a YAML frontmatter block. The importer
consumes these fields for targeting and resolution:

| Field            | Required | Notes                                                         |
| ---------------- | -------- | ------------------------------------------------------------- |
| `identifier`     | Yes      | Stable, kebab-case, unique across the repo                    |
| `name`           | Yes      | Human-readable display name                                   |
| `description`    | Yes      | One-paragraph purpose, rich in match keywords                 |
| `versionLabel`   | Yes      | SemVer-style, e.g. `"1.0.0"`                                  |
| `layer`          | Yes      | `SAP_PRODUCT_VERSION` for S/4HANA-version-specific content   |
| `priority`       | Yes      | Integer — deterministic ordering (lower = higher precedence)  |
| `s4hanaVersions` | Yes      | Targeting hint — version list this skill applies to           |
| `industries`     | Yes      | `["all"]` for universal, or narrow list (e.g. `["retail"]`)   |
| `modules`        | Yes      | SAP module codes this skill covers                            |
| `artifactTypes`  | Yes      | `["process-guide", "transaction-reference", ...]`             |

## Layer Values

| Layer                    | Meaning                                                    |
| ------------------------ | ---------------------------------------------------------- |
| `PLATFORM_SAFETY`        | Cross-cutting guardrails (auth, audit, compliance)         |
| `SAP_BASELINE`           | Generic, version-independent SAP guidance                  |
| `SAP_PRODUCT_VERSION`    | Tied to a specific S/4HANA release (this repo's default)   |
| `MODULE_PROCESS`         | End-to-end process content for one SAP module              |
| `INDUSTRY`               | Industry-specific (retail, oil & gas, etc.)                |
| `CUSTOMER_METHODOLOGY`   | Customer-owned methodologies                               |
| `S4_SYSTEM`              | S/4HANA system-level / technical content                   |
| `PROJECT`                | Project planning, governance, delivery                     |
| `ARTIFACT_TYPE`          | Cross-cutting artifact patterns (IDoc, CDS view, etc.)     |

## Contributing

1. Pick the right path: `<pathPrefix>/<skill-folder>/` where `<pathPrefix>` is
   typically `skills/<product>/<version>`.
2. Write the `SKILL.md` first; the `identifier` field is the canonical key.
3. Keep section files numbered (`01-`, `02-`, ...) and kebab-case.
4. Use `metadata.yaml` only for supplementary fields that don't belong in
   frontmatter (owner, lastReviewed, tags, etc.).

## Identifier Resolution

The importer's `discoverSkillFolders` looks for `identifier` in frontmatter
first. If it's missing, the identifier is derived from the folder path and
recorded as a validation warning — prefer always setting it explicitly.
