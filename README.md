# Skills

A personal collection of reusable instructions for Codex and other coding agents that support `SKILL.md`.

## Skills

- [Teach](.agents/skills/teach/SKILL.md) guides a course through lessons, teach-back, and practice. This is the workspace version used in [QuantumNetworking](https://github.com/sean-rogers-t/QuantumNetworking/tree/e427fe4809e80d7e9f72d50618b354305abb204a/.agents/skills/teach).
- [Socratic Workshop](.agents/skills/socratic-workshop/SKILL.md) helps a learner refine their own explanation through one question or hint at a time.
- [Jane Street’s Socratic Tutor](.agents/skills/socratic-tutor/SKILL.md) uses a diagnostic, a skill map, and spaced review to teach toward mastery.

The [ChatGPT version of Teach](variants/chatgpt/teach/SKILL.md) keeps course files in persistent ChatGPT storage. It lives outside `.agents/skills/` so the workspace version is the only discoverable `teach` in this repo.

## Use in Codex

Open this repository as a workspace and invoke the skill you want by name, such as `$teach`, `$socratic-workshop`, or `$socratic-tutor`. To use a skill in another project, copy its whole directory into that project’s `.agents/skills/` folder so its references and license travel with it.

```text
.agents/skills/<skill-name>/SKILL.md
```

## Credits

- **Matt Pocock** created the original Teach skill. Sean Rogers’s workspace version combines ideas from Teach and Socratic Workshop. See [upstream Teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach), the [Teach license](.agents/skills/teach/LICENSE-MATT-POCOCK), and the [ChatGPT adaptation notes](variants/chatgpt/teach/references/provenance.md).
- **smashburger-dev** created Socratic Workshop. The version here adapts its file and source handling for ChatGPT and includes the original visualization shell and examples. See the [upstream revision](https://github.com/smashburger-dev/socratic-workshop/tree/a3d7134c40984670ff7d17967b1c56cae288ee81), [adaptation notes](.agents/skills/socratic-workshop/references/provenance.md), and [MIT license](.agents/skills/socratic-workshop/LICENSE).
- **Jane Street Group, LLC** created Socratic Tutor. Its `SKILL.md` is copied unchanged from [Jane Street’s agent skills repo](https://github.com/janestreet/agent_skills/tree/469868f4489cbdbe178c775a0af05bb6bef63689/socratic-tutor). See the [MIT license and copyright notice](.agents/skills/socratic-tutor/LICENSE.md).
