# Technical Writing skill

A reusable guide for writing and reviewing explanations, proofs, design rationales, and investigation reports. It encourages plain English, standard notation, explanations of complex equations, and conclusions supported by the evidence.

The instructions are in [SKILL.md](SKILL.md). This skill requires only an agent that can read Markdown files.

## Add it to Codex desktop

Open the project where you want to use the skill. If this repository is already on your computer, send Codex this prompt.

> Install the skill in skills/technical-writing into this project's .agents/skills/technical-writing directory, then confirm that you can discover it.

You can also install it yourself. Run these commands from this repository's root in a macOS or Linux terminal.

```sh
mkdir -p .agents/skills
cp -R skills/technical-writing .agents/skills/
```

For use across your projects, copy the folder into your personal skills directory instead.

```sh
mkdir -p ~/.agents/skills
cp -R skills/technical-writing ~/.agents/skills/
```

On Windows, the corresponding personal directory is `$HOME\.agents\skills`. In PowerShell, from this repository's root, run the following.

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse "skills\technical-writing" "$HOME\.agents\skills\"
```

If you received only the downloaded `SKILL.md`, create a `technical-writing` folder in your chosen skills directory and put the file inside it. The final path should end in `technical-writing/SKILL.md`.

Codex detects local skills automatically. If the skill does not appear, restart the app and reopen the project. You can inspect available skills in the app's Skills view. [Official Codex skill documentation](https://learn.chatgpt.com/docs/build-skills)

## Add it to OpenMath OS

Upload [SKILL.md](SKILL.md) to your OpenMath OS project, then send the agent this prompt.

> Read the uploaded technical-writing SKILL.md. Install it as .skill/technical-writing/SKILL.md in this project, preserving its name and description. Load the technical-writing skill and use it when drafting or reviewing technical writing.

If this repository is already available in the project's workspace, ask the agent to copy `skills/technical-writing` into `.skill/technical-writing`, then load it. You can also run the following commands from this repository's root in the project terminal.

```sh
mkdir -p .skill
cp -R skills/technical-writing .skill/
```

The OpenMath OS harness discovers project skills under `.skill/` and provides a `skills_load` tool for loading them by name. It also supports loading a supplied URL to a skill's `SKILL.md` or a ZIP of its folder. [OpenMath OS harness skill instructions](https://github.com/openmathmodel/open-math-harness/blob/main/prompts/templates/agents/skills.md)

## Use the skill

In Codex, include the skill name in your request.

> Use $technical-writing to revise this proof. Preserve the argument and explain unfamiliar notation in words.

In OpenMath OS, ask for it by name.

> Load the technical-writing skill and use it to review this explanation for clarity and precision.

Another example for either platform is the following.

> Use the technical-writing skill to edit this investigation report. Make clear what the experiments establish and which assumptions the conclusion depends on.

To use it immediately in any agent chat with file access, provide `SKILL.md` and ask the agent to read and follow it for the task.

## Share or customize

Share this folder or its `SKILL.md`. Edit the installed copy to change the writing guidance. Keep the YAML `name` and `description` at the top so the host can discover the skill.

Installation instructions follow the Codex documentation and OpenMath OS harness instructions checked on 12 December 2026. The desktop and hosted upload flows have not been tested in this workspace.
