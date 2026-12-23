# UP Mac :balloon:

**UP**grade your **Mac** programs via CLI.

## Features

If installed, the following programs will be upgraded:

- [brew](https://brew.sh/) formulae and casks
- [yarn](https://classic.yarnpkg.com/) 1 global packages
- [mas](https://github.com/mas-cli/mas)
- [gem](https://rubygems.org)
- [fisher](https://github.com/jorgebucaran/fisher) plugins
- [dotfiles](https://github.com/thoughtbot/dotfiles)
- [tldr](https://github.com/tldr-pages/tldr)
- [gh](https://cli.github.com/) extensions
- [z](https://github.com/jethrokuan/z) directory cache

A step that fails does not stop the others. Failed steps are listed at the
end, the exit code is `1` and the output of each step is in `log/`.

### Optional

- Enable yarn autoclean

```sh
# fish
# cd (yarn global dir)

# bash
cd "$(yarn global dir)"

yarn autoclean --init
```

## Usage

- Download script

```sh
curl --remote-name https://raw.githubusercontent.com/rodrigobdz/up-mac/main/up-mac
```

- Run script

```sh
bash up-mac 2>&1 | tee ~/up-mac.log
```

- Optionally, review the log

```sh
less ~/up-mac.log
```
