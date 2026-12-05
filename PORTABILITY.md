# Use the baseline with multiple assistants

Each [skill folder](plugins/socle-en/skills) contains its `SKILL.md` instructions
and any templates it needs. Install or import whole folders to preserve
relative links. Skill names stay the same across assistants.

## Codex and Gemini CLI

Both tools discover user skills under `~/.agents/skills/`. From the root of
a baseline clone, copy the folders for the chosen language. The command
reports and preserves existing entries. When updating, replace only the copies
that came from the baseline.

```sh
socle="$(pwd -P)"
destination="$HOME/.agents/skills"
mkdir -p "$destination"
for source in "$socle"/plugins/socle-en/skills/*; do
  target="$destination/${source##*/}"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf 'Entry already exists: %s\n' "$target"
  else
    cp -R "$source" "$target"
  fi
done
```

Start a fresh session and check the catalogue with `/skills` in Codex or
`gemini skills list` in Gemini CLI. For example, ask “Use `critical-analysis` to
review this project.” You can also invoke it in the Codex skill picker with
`$critical-analysis`.

Keep working repository instructions in `AGENTS.md`. For Gemini CLI, add a
[GEMINI.md](GEMINI.md) containing the single line `@AGENTS.md` if the repository
uses the default context file name. The project profile identifies the access,
commands, and environments the skills need.

## ChatGPT

If your workspace offers **Plugins → Skills**, create one archive per skill and
import it through **Add → Upload from your computer**. For example, run this
command from the root of the clone to archive the skill and its template in the
system temporary directory. After importing the skill, use `@` to select it
in the chat.

```sh
(cd plugins/socle-en/skills && zip -r "${TMPDIR:-/tmp}/critical-analysis.zip" critical-analysis)
```

Also import any related skills the workflow calls for and provide the project
documents available to the chat. Steps that require a repository, shell,
quality gate, or remote environment depend on the session's access and tools.
If the Skills interface is unavailable, attach the `SKILL.md`, relevant
templates, and project instructions to the chat for one-off use.

## Gemini web

Use the body of `SKILL.md` as a Gem's instructions and attach any templates and
project documents it needs under **Knowledge**. Add related skills as documents
when the mission calls for them. The Gem provides reusable instructions. Use
Gemini CLI to discover skills in the clone and access the local workspace.

## Roles and delegation

The [role files](plugins/socle-en/agents) are native Claude Code definitions. In
other tools, use the Markdown body as the mission instructions and explicitly
load the skills listed in `skills`. For example, ask “Follow the
`design-system-compliance` role, load the skills listed in its file, and report
discrepancies with evidence.”

If the session supports delegation, pass the role file and brief to a subagent.
For an independent review, use a subagent or separate session that did not do
the work. The `model`, `tools`, and `skills` fields are configured for Claude
Code. Configure technical restrictions such as read-only access in the tool
running the role.
