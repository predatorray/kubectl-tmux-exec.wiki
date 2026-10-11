## TL;DR

1. Upgrade `kubectl tmux-exec` to [v0.4.0](https://github.com/predatorray/kubectl-tmux-exec/releases/tag/v0.4.0) or later.
2. Upgrade `kubectl` to [v1.26.0](https://github.com/kubernetes/kubernetes/releases/tag/v1.26.0) or later.
3. [Enable the shell completion of `kubectl`](#enable-the-shell-completion-of-kubectl).
4. If the plugin is installed by Krew, [follow the additional steps](#additional-steps-for-krew).

## Step-by-Step

Here are the steps to enable it in your terminal.

### Check the version of the plugin

Run the following command to check the version of the plugin.

```sh
kubectl tmux-exec --version
```

The version in the output must be `0.4.0` or later, for example:

```txt
0.5.0 (commit = ...)
```

If it is not, upgrade the plugin in the same way it was installed.

#### Homebrew

```sh
brew upgrade kubectl-tmux-exec
```

#### Krew

```sh
kubectl krew upgrade tmux-exec
```

#### Manually

Download the [latest release](https://github.com/predatorray/kubectl-tmux-exec/releases/latest).

### Check the version of `kubectl`

```sh
kubectl version --client
```

The Client Version in the output must be `v1.26.0` or later. Earlier versions do not support completion for plugins.

```txt
Client Version: v1.26.0
Kustomize Version: v4.5.7
```

If it is not, follow the [official guide](https://kubernetes.io/docs/tasks/tools/) to upgrade `kubectl`.

### Enable the shell completion of `kubectl`

The plugin completion is provided through the completion of `kubectl` itself, so it must be enabled first. Add the line for your shell to its startup file and restart the shell.

#### Bash (`~/.bashrc`)

```sh
source <(kubectl completion bash)
```

This requires the [bash-completion](https://github.com/scop/bash-completion) package.

#### Zsh (`~/.zshrc`)

```sh
source <(kubectl completion zsh)
```

#### Fish (`~/.config/fish/config.fish`)

```sh
kubectl completion fish | source
```

See [the kubectl documentation](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#enable-shell-autocompletion) for more details. Run `kubectl get <TAB>` to check that it works.

### Make sure the completion script is on the `PATH`

```sh
which kubectl_complete-tmux_exec
```

The output should look like this:

```txt
/usr/local/bin/kubectl_complete-tmux_exec
```

#### Additional Steps for Krew

Krew does not add the completion script to the `PATH` (see [this issue](https://github.com/kubernetes-sigs/krew/issues/812) for more information), so a symbolic link has to be created manually.

Replace `v0.5.0` with the version you are using. Run `ls "${KREW_ROOT:-$HOME/.krew}/store/tmux-exec/"` to find it.

```sh
ln -sf "${KREW_ROOT:-$HOME/.krew}/store/tmux-exec/v0.5.0/bin/kubectl_complete-tmux_exec" "${KREW_ROOT:-$HOME/.krew}/bin/kubectl_complete-tmux_exec"
```

Then run `which kubectl_complete-tmux_exec` again to check that it is on the `PATH`.

Krew removes the old version after an upgrade, so run the command again with the new version after each `kubectl krew upgrade tmux-exec`.

### Try it out

Type `kubectl tmux-exec --` and press <kbd>Tab</kbd>. The options of the plugin should be listed.

Global flags of `kubectl` must come after the plugin name. For example, `kubectl tmux-exec -n foo <TAB>` works, but `kubectl -n foo tmux-exec <TAB>` does not.

If nothing is listed, run the following command to see what `kubectl` returns:

```sh
kubectl __complete tmux-exec ''
```