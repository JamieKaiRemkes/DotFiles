# Dotfiles

Repo: <https://git.jkr.digital/kai/DotFiles>

## Pattern
This repo is meant for dotfile storage inspired by [this](https://www.atlassian.com/git/tutorials/dotfiles) article. Using a bare git repo makes git the only requirement to setup a new machine or to sync config across devices.

### Device specific config
Use branches to store config differences for different devices. This way you can still sync changes trough the main branch and use the branch as a device specific "patch" to apply minor changes.

## Quick Install

### On your own machine
One line — installs and syncs back to the repo it cloned from (`kai/DotFiles`):
```sh
curl -fsSL https://git.jkr.digital/kai/DotFiles/raw/branch/main/install.sh | bash
```

### Start your own copy
One line — clones this repo as `upstream`, pushes everything to *your* remote as
`origin`, and `dot sync` pulls updates from here and pushes to your copy.
The source clone is anonymous (public HTTPS) — the only credentials needed are
for *your* remote. Create the empty target repo first (any Forgejo, GitHub, …
remote, SSH or HTTPS URL), then:
```sh
curl -fsSL https://git.jkr.digital/kai/DotFiles/raw/branch/main/install.sh \
  | bash -s -- --remote git@git.jkr.digital:you/DotFiles.git
```

Both accept options:
```sh
curl -fsSL https://git.jkr.digital/kai/DotFiles/raw/branch/main/install.sh \
  | bash -s -- --branch my-device --ssh-key ~/.ssh/git.jkr.digital --remote <url>
```

> **Note:** public repos on `git.jkr.digital` clone over HTTPS anonymously —
> no account or token needed. (There's no such thing as anonymous SSH clone:
> SSH always requires a registered key, so the public read path is HTTPS.) The
> installer routes pushes over SSH (`git@git.jkr.digital:kai/DotFiles.git`), so
> `dot sync` needs an SSH key for `git.jkr.digital` (e.g.
> `~/.ssh/git.jkr.digital`, picked up automatically, or pass
> `--ssh-key ~/.ssh/<key>`). HTTPS push also works if you prefer an access
> token: `git remote set-url --push origin https://<user>:<token>@git.jkr.digital/kai/DotFiles.git`.

The installer handles:
- **zsh** — installs & sets as default shell
- **Homebrew** — installs if missing
- **Oh My Zsh** — installs if missing
- **Dotfiles** — clones the bare repo to `~/.dotfiles` and checks out
- **Znap** — zsh plugin manager
- **asdf** — version manager (used for Java)
- **Brewfile** — installs all taps, formulae, casks & VS Code extensions

## Manual Setup
If you prefer to set up step by step:

### Install zsh & Oh My Zsh
```sh
sudo apt install zsh &&
chsh -s $(which zsh) &&
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### Clone the repo
Over public HTTPS (pushes are routed over SSH automatically):
```sh
git clone --bare https://git.jkr.digital/kai/DotFiles.git ~/.dotfiles
git --git-dir=$HOME/.dotfiles remote set-url --push origin git@git.jkr.digital:kai/DotFiles.git
```

Or fully over SSH:
```sh
git clone --bare -c "core.sshCommand=ssh -i ~/.ssh/git.jkr.digital" git@git.jkr.digital:kai/DotFiles.git ~/.dotfiles
```

### Checkout
```sh
alias dot="git --git-dir=$HOME/.dotfiles --work-tree ~" &&
dot checkout main --force &&
source ~/.zshrc
```

## Usage

### The `dot` CLI
A CLI that wraps the bare git repo and adds convenience commands. Works from any directory.

```sh
dot <command> [args]
```

| Command | Description |
|---|---|
| `dot sync` | Pull (rebase + autostash) and push — pulls `upstream` first in copy mode |
| `dot brew-sync` | Install remote Brewfile packages, dump local state, commit & push |
| `dot install` | Run the full dotfiles installer |
| `dot edit` | Open dotfiles in VS Code |
| `dot help` | Show usage information |
| `dot <git cmd>` | Any git command passed to the bare repo |

#### Examples
```sh
dot sync                          # pull + push
dot brew-sync                     # sync Homebrew packages across machines
dot status                        # see changed dotfiles
dot add -f ~/.config/new/file     # track a new file
dot commit -m "feat: add config"  # commit with conventional commit
dot log --oneline                 # view history
dot diff                          # see uncommitted changes
```

### Aliases
Shorthand aliases are available for common operations:

| Alias | Expands to |
|---|---|
| `dst` | `dot status` |
| `da` | `dot add -f` |
| `daa` | `dot add -u` |
| `dc` | `dot commit` |
| `dcm` | `dot commit -m` |
| `dp` | `dot push` |
| `dplr` | `dot pull --rebase` |
| `dplra` | `dot pull --rebase --autostash` |
| `drm` | `dot rm` |
| `de` | `dot edit` |

### Brew sync
Sync Homebrew packages across machines. This merges packages from remote with your local installs:

```sh
dot brew-sync
```

What it does:
1. **Pulls** latest dotfiles (picks up Brewfile changes from other machines)
2. **Installs** any packages from the remote Brewfile not yet installed locally
3. **Dumps** all currently installed packages back into the Brewfile
4. **Commits & pushes** if the Brewfile changed

### Tracking new files
Since the bare repo ignores untracked files by default, you need to force-add new files:

```sh
dot add -f ~/.config/some/new-file
dot commit -m "feat: track new config file"
dot push
```
