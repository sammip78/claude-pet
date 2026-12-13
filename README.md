# /pet

A tiny pixel you that sits above the prompt in Claude Code and reacts while Claude works. It thinks along with Claude, sweats when tests fail and cheers up when they pass or a push goes through.

![The default pet standing, working on a laptop, happy and worried](docs/moods.png)

Made by Sam Biradar.

## Install

At the prompt of a terminal session:

```
/plugin install pet --marketplace sammip78/claude-pet
```

From a shell:

```bash
claude plugin install pet --marketplace sammip78/claude-pet
```

In the desktop app, click + next to the prompt box, then Plugins, Add marketplace with `sammip78/claude-pet`, then Add plugin.

## Make your own

Everyone starts with the default pet above. Run `/pet` with a photo of yourself and Claude draws your own, which then shows in every chat.

```
/pet ~/Pictures/me.jpg
```

You can attach the photo to the message instead of giving a path. Claude asks for your first name and outfit if it can't tell, previews the four moods and saves the pet once it looks like you. Only make a pet of yourself or someone who has agreed to it.

`/pet quiet` turns its comments off and `/pet talk` turns them back on.

## What it reacts to

| When | Mood | It says |
|---|---|---|
| Claude starts a turn | Working on a laptop | |
| A test run fails | Worried, with a sweat drop | Tests red. Deep breath. |
| Tests pass again after failing | Working | Back to green. |
| `git push` succeeds | | Pushed. No going back. |
| `gh pr create` succeeds | | PR is up. Good luck out there. |
| A turn ends in an error | Worried | That did not go well. |
| A turn ends normally | Happy if it has something to say, otherwise standing | The push or PR line, "That one took a while." after two minutes, or a short sign-off every third turn |

Test runs are spotted from the command Claude runs (vitest, jest, mocha, pytest, Playwright, `npm test` and friends, `go test`, `cargo test`). A failure counts if the command fails or its output reports failed tests.

## Where it shows

On desktop the whole pet stands above the prompt with a light outline, and a thought bubble appears beside its head while Claude works. A terminal shows head and shoulders only, with no outline or bubble.

## Privacy

The plugin makes no network requests. Drawing your pet is an ordinary Claude turn, so your photo is handled like any other image you share in a chat. The finished pixel art is kept in the plugin's own storage.

## How it's built

| Path | What it is |
|---|---|
| `hooks/register.tsx` | The mod that draws the pet, picks its mood and answers `/pet quiet` and `/pet talk` |
| `hooks/sam.ts` | The default pet, and the template every new pet starts from |
| `hooks/pet.test.tsx` | Tests for the mod |
| `skills/pet/SKILL.md` | How Claude turns a photo into a pet |
| `skills/pet/preview.py` | Renders a pet's four moods to a PNG so the art can be checked before saving |

A pet is 24 × 38 pixels: a palette, a body and the rows each mood swaps in. `skills/pet/SKILL.md` maps out which rows hold what.

## License

MIT. See [LICENSE](LICENSE).
