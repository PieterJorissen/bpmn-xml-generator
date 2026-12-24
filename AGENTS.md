# AGENTS.md

Guidance for agents working in this repository.

## What this repository is

An **opencode skill** for generating valid BPMN 2.0 XML compatible with BPMN 2.0-compliant process
engines. It has no build system or test runner — it is documentation, skill configuration, and
the two scripts that lay out and validate the output.

The skill lives at `.opencode/skills/bpmn-xml-generator/`, one of the directories opencode scans
for skills, and is invoked automatically when a user asks to create, model, or convert a business
process or BPMN diagram.

Shell commands in this repository, including those the skill tells the agent to run, are
**PowerShell**.

## File structure

```
.opencode/skills/bpmn-xml-generator/
  SKILL.md                        # Entry point: frontmatter + all authoring rules
  references/
    elements.md                   # Full attribute reference for every supported element
    examples.md                   # 4 complete valid BPMN examples
    validation-errors.md          # bpmn-moddle parse errors and fixes
  scripts/
    finish.ps1                    # The finish command: sets up the runner, runs finish.mjs
    finish.mjs                    # Layout (lanes, data objects) and every validation check
data-process-preview.html         # Browser page showing spreadsheet values on a diagram
install.ps1                       # PowerShell installer
```

`SKILL.md` frontmatter uses only the fields opencode recognises: `name` (must match the directory
name), `description`, and the optional `license`, `compatibility`, and `metadata`. Anything else is
ignored.

## Architecture and design constraints

### Output constraints
- **Plain BPMN 2.0 by default — a portability choice, not a compatibility one.** A `camunda:`
  namespace is schema-valid and imports into bpmn.io cleanly; vendor-neutral output is preferred so
  files work in any conforming tool. Assignment uses standard `<potentialOwner>` /
  `<humanPerformer>`; decision refs, connector config and variable mapping are left to the engine
- Output must be schema-valid against the OMG BPMN 2.0 XSD and import into bpmn-js with no warnings
- **A `<bpmndi:BPMNDiagram>` section is mandatory** — without it bpmn.io reports "no diagram to
  display" and renders nothing. It is generated with `bpmn-auto-layout`, never by hand
- Child elements follow schema order: `incoming`/`outgoing` first, event definitions last,
  process-level `<property>` before the flow elements
- An `<ioSpecification>`, if present, needs both `<inputSet>` and `<outputSet>`; a
  `<dataInputAssociation>` needs a `<targetRef>`, and refs name element ids, not variable names
- Expression syntax: `{{variables.fieldName}}` — a convention, not BPMN; bpmn.io treats conditions
  as opaque text and each engine differs
- Timer values: ISO 8601 only — `{{...}}` is not valid inside a timer expression
- `<process isExecutable="true">` is mandatory
- `targetNamespace` on `<definitions>` is mandatory (any valid URI; the engine does not read it —
  `http://bpmn.io/schema/bpmn` is the conventional default for new files)
- `<message>`, `<signal>`, and `<error>` must be siblings of `<process>` inside `<definitions>`
- Not supported: CMMN, Choreography, Conversation, DataStore

### Output conventions
- Process IDs: kebab-case (becomes the process key in the engine)
- Flow IDs: `flow_{source}_to_{target}`; gateway IDs: `gw_{purpose}`
- All `<sequenceFlow>` elements grouped at the bottom of `<process>`, after all nodes
- 2-space indentation throughout

### Information gathering (skill behaviour)
The skill must ask before writing whenever the process description is incomplete. Required:
process key, name, happy-path steps, human tasks with assignees, service tasks with implementation
type, and any gateway conditions. All missing items go into a single `question` call, whose
`options` are built from the user's own words — never from an invented assignee, condition or
value; `options: []` makes an entry a free-text question. Not every client registers the tool (the
app, CLI and desktop do), so the skill falls back to asking in plain text in one reply. When the
user says to go ahead without them, the skill settles every item itself and lists its decisions
after the file.

## Editing guidelines

- `SKILL.md` is the source of truth for skill behaviour. All rules, patterns, and constraints live
  there. Keep it lean — content that does not change the output does not belong in it.
- Anything the agent would have to copy out verbatim belongs in `scripts/`, not in `SKILL.md`:
  text in `SKILL.md` is paid for on every load, and again as output if the agent must retype it.
  The agent runs the scripts by path and never reads them.
- `scripts/finish.mjs` is the validator. A change there is verified by running `finish.ps1` over
  every example plus a file that should fail; `finish.ps1` stays ASCII and is invoked as a script
  block (see `SKILL.md` §7), so it must not rely on `$PSScriptRoot`.
- `elements.md` is reference-only — update it when supported engine extensions change.
- `examples.md` examples must stay schema-valid and importable into bpmn-js with no warnings, and
  each must carry its own `<bpmndi:BPMNDiagram>`. Verify any change by extracting the XML from the
  Markdown and running it through both `xmllint --schema` (OMG BPMN20.xsd) and a bpmn-js import —
  validate what is in the file, not what you intended to write.
- `validation-errors.md` — add entries as new error patterns are found; keep codes sequential.
- XML escaping in examples: `&&` → `&amp;&amp;`, `<` → `&lt;` in element content and attribute
  values.
