# Neoil Zsh Custom Theme

A rainbow color theme for the command line you type into Zsh, designed for Termux. Each character cycles through the palette from the supplied visual guide.

## Install in Termux

1. Install Zsh, Git, and Termux's shell-changing utility:

   ```sh
   pkg install zsh git termux-auth
   ```

2. Clone this private repository into `~/neoil` using your configured GitHub authentication:

   ```sh
   git clone git@github.com:MadMachinist430/Neoil-Zsh-Custom-Theme.git "$HOME/neoil"
   ```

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