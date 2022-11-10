## TL;DR;

1. Upgrade `kubectl tmux-exec` to at least [v0.4.0](https://github.com/predatorray/kubectl-tmux-exec/releases/tag/v0.4.0).
2. Upgrade `kubectl` to at least [v1.26.0-alpha.3](https://github.com/kubernetes/kubernetes/releases/tag/v1.26.0-alpha.3).
3. If installed by `Krew`, please [follow the additional steps](#Additional-Steps-for-Krew).

## Step-by-Step

Here are the steps to enable it in your terminal.

### Check the version of the plugin

Run the following command to see if you are using the latest version.

```sh
kubectl tmux-exec --version
```

The version in the output must be at least `0.4.0`,

```txt
0.4.0 (commit = 3d6a5b36d99b2b462f97d422c094ca66d5a963e3)
```

If not,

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
kubectl version --short --client
```

The Client Version in the output must be at least `v1.26.0-alpha.3`,

```txt
Client Version: v1.26.0-alpha.3
Kustomize Version: v4.5.7
```

Since this alpha version has not been released yet, you find the download link of the binary from the [CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.26.md#client-binaries-2).

### Make sure the completion script is on the `PATH`

```sh
which kubectl_complete-tmux_exec
```

The output should be like
```sh
/usr/local/bin/kubectl_complete-tmux_exec
```

#### Additional Steps for Krew

Currently, Krew does not support installing the completion script automatically (see [this issue](https://github.com/kubernetes-sigs/krew/issues/812) for more information) to the `PATH`, we need to manually create a symbolic link by the following command.

(Replace `v0.4.0` with the plugin version you are using)
```sh
ln -s "$HOME/.krew/store/tmux-exec/v0.3.0/bin/kubectl_complete-tmux_exec" "$HOME/.krew/bin/kubectl_complete-tmux_exec"
```

Finally verify if it is on the `PATH` again by `which kubectl_complete-tmux_exec`.
```