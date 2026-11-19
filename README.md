# ui-council

Get independent visual feedback on user interfaces, figures, and plots.
Reviewers score the visuals in each round, and their feedback guides revisions.
The loop stops when every score meets the target, progress stalls, or the
round limit is reached.

## Install

Run the command for your agent in Bash or PowerShell.

### Global

Clone into your home directory to use the skill across projects.

```sh
git clone "https://github.com/EduardoDellaNoce/ui-council" "$HOME/.claude/skills/ui-council" # Claude Code
git clone "https://github.com/EduardoDellaNoce/ui-council" "$HOME/.agents/skills/ui-council" # Codex
```

### Project-specific

Run the command from the root of the project where you want the skill.

```sh
git clone "https://github.com/EduardoDellaNoce/ui-council" ".claude/skills/ui-council" # Claude Code
git clone "https://github.com/EduardoDellaNoce/ui-council" ".agents/skills/ui-council" # Codex
```

Use `git clone` if the project's `.gitignore` excludes the skill path.
Otherwise, replace `git clone` with `git submodule add` in the matching command.

To update a clone, run `git pull` in its directory. To update a submodule,
run `git submodule update --remote -- <skill-path>` from the project root.
Then stage and commit the updated submodule pointer in the project.

## Use

Invoke `/ui-council` in Claude Code or `$ui-council` in Codex. You can also ask
the agent to “run ui council on the results chart, focusing on readability
and color accessibility.” Explain what the visual should communicate.
For interactive work, describe the main tasks and states.

Use the same set of cases, window sizes, and states in every round where
applicable. Run basic checks for issues such as clipped text and poor
contrast. Each new round uses fresh reviewers and side-by-side screenshots.
Reviewers separate defects from preferences. The loop ends when it reaches
the score target, stalls, or hits the 20-round limit. See [SKILL.md](SKILL.md)
for the scoring and stopping rules.

## Credit and license

Theo Browne's [council skill][upstream-skill] in [tstack][upstream] inspired the
independent review loop. Eduardo Rodrigues Della Noce substantially adapted
it for visual work with two reviewers, screenshot-based comparisons, and
scores for each visual review category.

The [MIT License](LICENSE) includes the original copyright notice.

[upstream-skill]: https://github.com/t3dotgg/tstack/tree/main/skills/council
[upstream]: https://github.com/t3dotgg/tstack
