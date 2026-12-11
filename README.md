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

   Open a new Termux session to use the new default. To try it only in the current session, run `zsh` instead.

The theme file is sourced, not run as a separate executable, so `chmod` is unnecessary. Keep your existing `.zshrc` and add the `source` line; do not replace it with a symlink to the project directory. Once Zsh is the default, it loads `~/.zshrc` automatically at startup, which loads the theme.
