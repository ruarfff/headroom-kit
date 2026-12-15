# Install Headroom Kit with Nix

Use Nix to install uv. Let uv manage Kit and its pinned Headroom dependency in your home directory. You can update Kit without changing your flake or tracking wheel hashes.

If you already use `headroom-kit-nix`, [remove the old wrappers](#moving-from-headroom-kit-nix) when you switch.

## Home Manager

Add this to your home configuration. Home Manager 26.11 includes the [uv module](https://github.com/nix-community/home-manager/blob/release-26.11/modules/programs/uv.nix). If you already enable uv, add `"headroom-kit"` to `programs.uv.tool.packages`.

```nix
{
  programs.uv = {
    enable = true;
    tool.packages = [ "headroom-kit" ];
  };
  home.sessionPath = [ "$HOME/.local/bin" ];
}
```

Apply your configuration as usual and open a new shell. Check the install without starting an agent or proxy.

```sh
command -v headroom-kit
headroom-kit --version
headroom-kit run copilot-app -- --help
```

Home Manager runs `uv tool install` and `uv tool upgrade` on each activation. Each switch needs access to your Python package index. Keep credentials in your usual uv credential store. If you need to switch offline, use [manual updates](#plain-nix-or-manual-updates).

Kit needs Python 3.13 or later. If uv cannot download Python, make Python 3.13 available before the first switch. If you use a custom tool directory, put the output of `uv tool dir --bin` on your `PATH` instead of `$HOME/.local/bin`.

## Plain Nix or manual updates

If your Home Manager lacks `programs.uv.tool.packages` or you prefer to choose when to upgrade, install `pkgs.uv` in `home.packages` or `environment.systemPackages`. Keep the tool directory on `PATH` as above. With flakes enabled, you can also get uv for the current shell with `nix shell nixpkgs#uv`.

```sh
uv tool install --python 3.13 headroom-kit
headroom-kit --version
```

Run `uv tool upgrade headroom-kit` when you want a new release. The [uv tool environment](https://docs.astral.sh/uv/concepts/tools/) persists after the shell exits. If you use a Nix-provided Python, keep `pkgs.python313` in your profile so the interpreter stays available.

## Moving from headroom-kit-nix

1. Check `headroom-kit status`. Once clients have exited, stop old proxies with `headroom-kit stop <port>` before switching installs.
2. Remove the old flake input, module import, `programs.headroom-kit` block and any other packages or aliases that supply the same commands. Keep your agents installed.
3. Move any custom defaults to [environment variables or a JSON file](configuration.md). For example, to keep VS Code Insiders on a separate port, add this to your Home Manager configuration.

   ```nix
   home.sessionVariables = {
     HEADROOM_VSCODE_CHANNEL = "insiders";
     HEADROOM_VSCODE_PORT = "8789";
   };
   ```

4. Apply the new configuration and run the checks above. If the wrong version appears, use `type -a headroom-kit` to find an older command on `PATH`.

Kit supplies the [agent shortcuts](../README.md#agents). Releases through 0.1.11 need the full command, for example `headroom-kit run copilot-app --` in place of `copilot-app-headroom`.

Kit does not put the standalone `headroom` command on your PATH. For Copilot, use `headroom-kit copilot-auth login` if you need to sign in. Leave `HEADROOM_COPILOT_APP_DATA_DIR` unset to use your [normal Copilot profile](usage.md#copilot-macos-app).
