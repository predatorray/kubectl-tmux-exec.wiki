> **NOTE**:
>
> If you are using Mac, using Homebrew to install the plugin is strongly recommended since it will help you install the dependencies automatically and you DO NOT need to follow the instruction below again.

The plugin needs the following programs:

 * tmux(1)
 * gnu-getopt(1) *(no longer required since v0.5.0)*

## Install Tmux

```sh
# Ubuntu
sudo apt-get install tmux

# CentOS
sudo yum install tmux

# MacOS
brew install tmux
```

Or, build from its source. ([Tmux's Wiki: Installing](https://github.com/tmux/tmux/wiki/Installing))

## Install gnu-getopt

> **IMPORTANT**: No longer required since v0.5.0
>
> The dependency on gnu-getopt has been removed. If you are using version v0.5.0 or later, you can skip this section entirely.
> The plugin now uses a built-in argument parser that works natively on all supported platforms, including macOS.

> **WARNING**: The following instructions apply only to macOS users running versions prior to v0.5.0:

```sh
brew install gnu-getopt

# add the following lines to your rc file.
export GNU_GETOPT_PREFIX="$(brew --prefix gnu-getopt)"
```