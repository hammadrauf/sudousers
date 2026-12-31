# What is Pipx?

`pipx` is a CLI tool for installing and running Python command-line applications in **isolated virtual environments (venvs)**, while still exposing their executables on your `PATH`.

Think of it like **`brew install`** or **`apt install`**, but specifically for Python CLI tools. Unlike **`pip install --user`** or global `pip`, it prevents two CLI tools from breaking each other's dependencies.

## How pipx Manages Virtual Environments

When you run `pipx install <app>`, `pipx` automates a four-step lifecycle:

1. **Creates an isolated virtual environment for each app.**  
   Each package gets its own directory under `~/.local/share/pipx/venvs/<app>` on Linux. Dependencies stay walled off inside that environment, so `tool-a` needing `requests==2.x` won't collide with `tool-b` needing `requests==3.x`.

2. **Installs the app and its transitive dependencies.**  
   `pipx` runs `pip` inside that environment, using the Python interpreter you specify or its default, to install the package and everything it requires.

3. **Exposes entry points on your `PATH`.**  
   Console scripts defined in the package's metadata are linked into `~/.local/bin` (configurable via `PIPX_BIN_DIR`), so you can run `<app>` directly without activating anything.

4. **Tracks upgrades, injections, and uninstalls.**

   - `pipx upgrade <app>` / `pipx upgrade-all`: upgrades apps inside their isolated environments.
   - `pipx inject <app> <extra-pkg>`: adds a plugin or extra library to that app's environment (useful when a tool expects plugins to be importable from its own Python environment).
   - `pipx uninstall <app>`: deletes that environment and cleans up its exposed links.

## What pipx Does Not Do Automatically

- **Project dependencies:** `pipx` doesn't manage library imports for your own projects. Use `venv`, `uv`, Poetry, or Conda for application or role code you're developing.
- **System packages and cross-environment CLI conflicts:** `pipx` doesn't reconcile system (`apt`) packages or conflicting CLIs across virtual environments. If `/usr/bin` has an older or conflicting binary ahead of `~/.local/bin` on `PATH`—or if two environments expose overlapping CLI names (such as `ansible` or `ansible-playbook` from `ansible-lint` and `molecule` installs)—the shell resolves whichever executable wins in `PATH` order. This can cause a CLI-versus-module version mismatch.

## References

- [Pipx Main Page](https://pipx.pypa.io/stable/)
- [Pipx Getting Started](https://pipx.pypa.io/latest/tutorial/getting-started.html)
