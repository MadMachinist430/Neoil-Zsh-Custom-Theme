# Neoil Zsh Custom Theme

A rainbow color theme for the command line you type into Zsh, designed for Termux. Each character cycles through the palette from the supplied visual guide.

## Install in Termux

1. Install Zsh:

   ```sh
   pkg install zsh git
   ```

2. Clone this private repository into `~/neoil` using your configured GitHub authentication:

   ```sh
   git clone git@github.com:MadMachinist430/Neoil-Zsh-Custom-Theme.git "$HOME/neoil"
   ```

3. Add this line to the end of `~/.zshrc`:

   ```zsh
   source "$HOME/neoil/neoil.zsh"
   ```

4. Start Zsh (or reload the config):

   ```sh
   zsh
   # Or, from an existing Zsh session:
   source ~/.zshrc
   ```

The theme file is sourced, not run as a separate executable, so `chmod` is unnecessary. Keep your existing `.zshrc` and add the `source` line; do not replace it with a symlink to the project directory.
