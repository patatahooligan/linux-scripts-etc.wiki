Just a notepad of ideas I eventually want to implement.

# General

* Automate deployment, maybe use a tool like GNU stow for this

# Initial Installation

* Determine a minimal package list that I will always want installed
* Find configuration files that will be consistent across installations both in /etc and in ~

# Zsh

* ~Make autosuggestions do a history search first, then default to autocompletion~ unpleasant due to lag (revisit as of [this update](https://github.com/zsh-users/zsh-autosuggestions/pull/487), try disabling the expensive completions)
* Figure out how to display gray font even on tty for autosuggestions
* Solve some symbols being truncated, eg symbols for git
* Find a theme that has the general structure of jonathan etc, but with less clutter and less intrusive aesthetics, eg like af-magic but with the path being displayed above the prompt to save space for long commands.