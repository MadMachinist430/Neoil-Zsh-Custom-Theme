# Neoil Zsh Custom Theme

A rainbow color theme for the command line you type into Zsh, designed for Termux. Each character cycles through the palette from the supplied visual guide.

## Install in Termux

1. Install Zsh, GitHub CLI, and Termux's shell-changing utility:

   ```sh
   pkg install zsh git gh termux-auth
   ```

2. Sign in to GitHub from Termux, then clone this private repository:

   ```sh
   gh auth login --hostname github.com --git-protocol https --web
   gh repo clone MadMachinist430/Neoil-Zsh-Custom-Theme "$HOME/neoil"
   ```

   Follow the sign-in prompt in your browser. This avoids needing to set up a Git SSH key first.

3. Add this line to the end of `~/.zshrc`:

   ```zsh
   source "$HOME/neoil/neoil.zsh"
   ```

4. To make Termux start Zsh instead of Bash every time, set Zsh as your login shell:

   ```sh
   chsh -s zsh
   ```

   This is the one-time shell change needed for Zsh and the theme to load automatically in new Termux sessions. Open a new session afterward. To try Zsh only in the current session, run `zsh` instead.

## Customize your Zsh setup

`neoil.zsh` is a Zsh theme script, not a Bash script. It can be customized, and your other shell settings can live in `~/.zshrc` alongside the theme source line. For example:

```zsh
alias ll='ls -lah'
export EDITOR=nano
```

Add your own aliases, environment variables, and other Zsh settings there. Keep the theme file sourced from `~/.zshrc`; the theme file is sourced, not run as a separate executable, so `chmod` is unnecessary. Keep your existing `.zshrc` and do not replace it with a symlink to the project directory.

## Zsh command history

When sourced, `neoil.zsh` saves Zsh history in `~/.zsh_history` and maps the up/down arrows to browse previous/next Zsh commands. It keeps up to 10,000 entries by default. Change the `HISTSIZE` and `SAVEHIST` values in `neoil.zsh` if you want a different limit. This is Zsh's history; Bash has its own separate history when you switch to Bash.

## Switch back to Bash

Bash is still available after making Zsh the default. To use Bash temporarily, run `bash`; when you run `exit` from that Bash session, you return to Zsh. To make Bash the default again for future Termux sessions, run:

```sh
chsh -s bash
```

Open a new Termux session to start in Bash again.