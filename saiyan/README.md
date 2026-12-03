# saiyan

A Claude Code mod: one bar above the prompt with two views, your Claude plan's usage limits and the subagents' progress, and a spiky-haired mascot that wears the model and the effort you work with. A click on the mascot picks the model and the effort for your next message.

It replaces agents-progress and usage-limits, the two mods this marketplace offered before: if you installed one, turn it off (see Install), or its band stacks with saiyan's. Its agents view is adapted from [savvy-progress](https://github.com/JohnnyVizz/claude-kit/tree/main/plugins/savvy-progress) by johnnyvizz (MIT).

## Screenshots

The bar folded, with the choice of model and effort open under it (dark, then light):

![The limits row: 5 h at 33%, resets in 51m; weekly at 11%, resets in 5d 4h. Under it, the models, Opus picked in blue, and the effort as five dots, four filled](https://raw.githubusercontent.com/MHermand/SaiyanMod/main/saiyan/docs/bar-and-choice.png)

The limits view unfolded: the context, the 5-hour session and the week, green, amber and red:

![Three blocks per state, each with an icon, a title, the time until the reset and a bar with the mark of a steady pace](https://raw.githubusercontent.com/MHermand/SaiyanMod/main/saiyan/docs/limits-unfolded.png)

The mascot for each model and effort, large and at the bar's size (still images: each head moves in the app):

![Twenty heads: black, yellow, blue and red hair for Haiku, Sonnet, Opus and Fable; asleep at low effort, smiling at medium, up to a shouting, flaming head at max](https://raw.githubusercontent.com/MHermand/SaiyanMod/main/saiyan/docs/mascots.png)

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install saiyan --marketplace MHermand/SaiyanMod
```

From a shell:

```
claude plugin install saiyan --marketplace MHermand/SaiyanMod
```

Answer `y` to add the marketplace, then pick a scope (the user scope comes first). In the desktop app, where `/plugin` does not run: click + next to the prompt box, then Plugins, Add marketplace with `MHermand/SaiyanMod`, then Add plugin. A mod installed at the user scope from a terminal also loads in the desktop app's local sessions.

If agents-progress or usage-limits is installed, turn it off:

```
claude plugin disable agents-progress@saiyan-mod
claude plugin disable usage-limits@saiyan-mod
```

## What it does

- **The bar** stands above the prompt from the session's start. ✕ puts it away until the next session; `/saiyan` brings it back. ⇄, before the fold toggle, switches between the two views; it stays dim until a subagent has run.
- **Limits view**, folded: `Limites`, then the 5-hour session and the week in two groups as wide, each with its bar, the percent used and the time until it resets. The thin mark on each bar is where a steady use of the window would stand now. Green while the bar is well before it, amber close to it, red past it (the limit comes before the reset) or once reached.
- **Limits view**, unfolded (▶): three blocks, the conversation's context (green under 60%, amber under 80%, red from 80%, with a warning that Claude will summarize the conversation), the 5-hour session and the week; under them, the session's estimated cost, its messages and its time. Toasts at 75% and 90% of a window, and when the pace will reach the limit before the reset.
- **Agents view**: a progress bar, the strongest model's head and `×N`. While a subagent runs, the bar counts the steps of the batch's subagents (`Tasks 1/3`). Once none runs, it counts the steps of the conversation's own task list (`Steps 2/6`) and is done only once every step is checked: a subagent done is not the work done. With no list, it stays on the subagents. Unfolded, one row per subagent, three at a time, with its mascot, model, effort and steps, then cost, tokens and time. Each subagent is asked to report its steps with `mcp__saiyan__step`. A subagent starting brings this view up.
- **The mascot** at the left wears the session's model as its hair (Haiku black, Sonnet yellow, Opus blue, Fable red) and its effort as its face and motion: asleep under its z's at low, smiling at medium, a sure smile with a slow aura at high, a cry with bolts at extra high, all out at max (shaking, hair in the wind, flaming aura, a flushing face, twinkling streaks). Its aura, its bolts and its flare at max keep to its hair's colour, greys for Haiku: red and orange are Fable's alone.
- **Choosing the model and the effort**: a click on the mascot opens a line under the bar, the models under the 5-hour window and the effort as five dots under the week. Your pick waits, line open or closed, and the mascot wears it; your next message goes on it from its first request, and the session keeps it after the answer. A slash command or an agent's notification leaves it waiting.
- **Language**: the flag at the foot of the unfolded bar cycles 🇺🇸 English, 🇫🇷 French and 🇪🇸 Spanish, remembered across sessions.
- **Narrow windows** (half a screen or less, in the desktop app): the folded limits row keeps the mascot, the 5-hour session and the buttons; the choice of model and effort takes two lines, models then effort; unfolded, the head drops how old the figures are and the footer the messages (the tokens in the agents view); the agents row keeps its bar without its title.

The limits come with Claude's replies on a Claude subscription (Pro, Max, Team); with an API key or a cloud provider there are none to show. Costs are estimates from token counts at API prices, not a bill. The motion stops when the system asks for reduced motion.

## Commands

- `/saiyan [usage|agents]`: shows the bar, on the view named.
- `/limits`: shows the limits view unfolded and prints the limits in the conversation.
- `/agents-info`: folds the agents list out or in.

## Settings

In `/config`, or in `~/.claude/settings.json`:

- `language`: the language before any flag is picked, `auto` (Claude Code's language when it is French or Spanish, else English), `en`, `fr`, `es`, `ru` or `he`. The limits view and the model choice speak English for `ru` and `he`.
- `alerts`: `on` or `off`, the usage toasts.
- `formHaiku`, `formSonnet`, `formOpus`, `formFable`: which form each model takes, `base` (black hair), `charged` (yellow), `super` (blue) or `ultimate` (red): its hair on the bar's mascot, its whole head and motion in the agents view.

```json
{ "pluginConfigs": { "saiyan": { "options": { "language": "fr", "alerts": "off" } } } }
```

## License

MIT. See [LICENSE](https://github.com/MHermand/SaiyanMod/blob/main/LICENSE).
