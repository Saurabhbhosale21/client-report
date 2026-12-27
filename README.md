# client-report

A Claude Code skill that turns your git changes into a plain-language report for a non-technical client. No code, no jargon.

For freelancers and agencies who need to explain finished work to a client.

## Install

You need [Claude Code](https://code.claude.com), [Node.js](https://nodejs.org) and git.

In VS Code, open the terminal (`` Ctrl+` ``) and run:

```
npx skills add Saurabhbhosale21/client-report -g -a claude-code
```

`-g` installs it for all your projects. Leave it out to install for the current project only.

Start a new Claude Code session after installing.

**Manual install:** copy the `skills/client-report` folder into `~/.claude/skills/` (on Windows, `C:\Users\<you>\.claude\skills\`).

## Use

Open your project in Claude Code and type:

| Command | Result |
| --- | --- |
| `/client-report` | Report on the current branch, or the last 7 days |
| `/client-report last 2 weeks` | Report on a period you choose |
| `/client-report in Hindi` | Report in another language |

You can also ask in your own words: "write a client update for this week".

## Example

From a sample shop project:

> # Update: Online shop, December work
>
> The cart total now calculates correctly. The coupon feature has been started but does not work yet.
>
> ## Fixed
> - **Cart total failed to calculate:** The total now works, including for an empty cart.
>
> ## How to check
> 1. Add two of the same item to the cart. The total should be the item price times two.
> 2. Remove everything from the cart. The total should be zero.
>
> ## Still pending
> - Coupon codes: the box and the "Apply" button are on the checkout page, but the button does nothing yet.

After the report you get a private **Before you send** list. It covers things such as untested work, guesses to confirm, or a password found in the code.

## Good to know

- The skill tells Claude only to read your repository, and not to commit, push or send anything.
- Claude can make mistakes. Read the report, and remove the private list, before you send it.

## License

[MIT](LICENSE)
