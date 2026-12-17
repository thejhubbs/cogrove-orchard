# CoGrove Orchard

This `@Orchard` brings the `@Heirloom` and your own applications together on one computer. The [Spec](CoGrove%20Orchard.mdai) says what they share. The optional [Charter](CoGrove%20Orchard%20Charter.mdai) says what you use this computer for.

## Clean Installation
### Before You Start
- VS Code, with the Claude Code extension installed and signed in.
- git, signed in to GitHub.
- On Windows, WSL: the `@Orchard` is cloned into the Linux side, and VS Code opens it from there.

### With an `@Agent`
Open the folder where you keep your projects in VS Code. In Claude Code, ask the `@Agent` to clone `https://github.com/thejhubbs/cogrove-orchard` into a new folder named `CoGrove Orchard` and follow its `AGENTS.md`.
The agent helps you name this computer, install the `@Heirloom` and plant your first `@Grove`. Open that `@Grove` as its own editor window, and start a chat there.

### By Hand
#### Clone the `@Orchard`
```bash
git clone https://github.com/thejhubbs/cogrove-orchard.git "CoGrove Orchard"
cd "CoGrove Orchard"
```

If you choose a different name for this computer in `@The System`, give the folder, the Spec and any Charter that name before installing. Keep the file titles and links in step. The operating system keeps its own name for the computer.

Read the Spec and Charter before using this copy on another computer. If the purpose differs, describe your own use under Framing in the Charter. One sentence is enough.

#### Clone the `@Heirloom`
`git clone https://github.com/thejhubbs/cogrove-heirloom.git Heirloom`.
The `@Heirloom` is its own repository, ignored by the `@Orchard`. Leave it as cloned: your own work is made in a `@Grove` of your own.

#### Install the `@Heirloom`
Open `Heirloom/` as its own editor window, and start an `@AI Session` there.
Ask for `@Install a Grove`, then `@Set Up a Grove`.

### Create a `@Grove` of Your Own
In `@AI Chat` in `Heirloom/`, ask for `@Create a Grove`. It talks through what the `@Grove` is for, plants it in `Groves/`, and writes its README.
Open the new `@Grove` as its own editor window, and ask for `@Install a Grove`, then `@Set Up a Grove`.
