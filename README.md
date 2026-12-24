# dotfiles
I use [chezmoi](https://chezmoi.io) to manage my macOS dotfiles.


## Setup a new machine
1. Install [homebrew](https://brew.sh/)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Install [chezmoi](https://www.chezmoi.io/)

```bash
brew install chezmoi
```

3. Initialize and apply dotfiles:

```bash
chezmoi init --apply shiqui
```
