# Install (model-agnostic)

This pack follows the [Agent Skills](https://agentskills.io/specification) open standard. One folder. One `SKILL.md`. Works anywhere the spec is implemented.

Folder must be named `qoft-qosmos` to match the YAML `name` field.

```
qoft-qosmos/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── tick-contract.md
    ├── tiers.md
    ├── instantiation.md
    ├── changelog.md
    └── install.md
```

This skill is a **Kernel v1.1 DEVELOP candidate**, pending formal adoption. It
does not supersede the repository root `SKILL.md` v1.0 and is not the full
ROFT/QOSMOS v27.3 runtime.

## Claude

- **Claude.ai Skills:** Settings → Capabilities → Skills → Upload the `qoft-qosmos` folder (or zip).
- **Claude Code:** copy the folder to `~/.claude/skills/qoft-qosmos/` (user) or `.claude/skills/qoft-qosmos/` (repo).
- **Claude Projects:** attach `SKILL.md` as project knowledge and add: “Apply this
  Kernel v1.1 DEVELOP candidate only when explicitly requested. Do not present
  it as adopted canon or invent QOFT operators. The root v1.0 contract remains
  authoritative for Public Typed Realization A.”

Implicit invocation is disabled in `agents/openai.yaml`. Invoke the candidate
explicitly by name.

## ChatGPT

- **Native Skills (Business / Enterprise / Edu / Codex / API):** upload the same folder. ChatGPT reads `name` + `description`, then loads `SKILL.md` when the task matches. Optional UI chrome lives in `agents/openai.yaml`.
- **Codex:** copy to `$HOME/.agents/skills/qoft-qosmos/` or `$REPO_ROOT/.agents/skills/qoft-qosmos/`. Invoke with `$qoft-qosmos` or `@`.
- **Custom GPT / Project (fallback):** paste the full `SKILL.md` into Instructions
  (or upload as a project file) and prepend: “This is a pending-adoption Kernel
  v1.1 DEVELOP candidate. Apply it only when explicitly requested; do not
  present it as adopted canon. Follow the firewall. Runtime metrics are not
  glyphs.”

## Other agents

Cursor, Codex CLI, Gemini agent hosts, and any client that implements agentskills.io: drop the folder into that product’s skills directory. Do not rewrite operators for the host.

## Pairing with HME

The calculus works independently. For memory experiments, follow the
[HME setup](https://github.com/donaldtuttle/HME#install-the-agent-skill-with-skillssh)
and its evaluation license. The optional `hme` companion uses the standalone
`hme_engine.HMEEngine` API from `holographic-memory-engine` 3.1.0.

- Write with `engine.encode_memory(..., operation="write")`, rank with
  `engine.retrieve_memory(...)` and inspect `engine.lineage.to_dict()`.
  A realization must specify how those calls support Σ◯ or Θλ.
- Keep archived QMesh records and IDs separate from `hme-v3` records. See
  [HME migration](https://github.com/donaldtuttle/HME/blob/main/docs/MIGRATION_V3.md).
- The optional `hme_runtime.FieldRuntime` finalizes telemetry after its event
  decision and optional write. Its measurements precede the decision. That
  telemetry alone cannot establish Kernel v1.1 compatibility. An adapter must
  emit exactly one Ψmeta_post after Λψ? and before the memory commit as specified
  by the [candidate tick contract](tick-contract.md).
