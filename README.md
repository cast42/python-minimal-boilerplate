# python-minimal-boilerplate

Modern minimal boilerplate for a Python project with following developer dependencies:

- from [Astral](https://astral.sh):
  - package manager for dependency management: `uv`,
  - linting: `ruff`,
  - type checking: `ty`
- testing: `pytest`, and
- [documentation](https://zensical.org/): `zensical`.

It uses command runner [`just`](https://github.com/casey/just) as a handy way to save and run project-specific commands.
Logging is optionally with [Pydantic Logfire](https://pydantic.dev/logfire) as an example, but you can easily switch to your own favorite logger.

## Installation

### Create a new repository starting from the template

Create a new repository from the template. Open the browser at
[https://github.com/cast42/python-minimal-boilerplate](https://github.com/cast42/python-minimal-boilerplate)
and click `Use this template` (Create a new repository). Give your new repository a name. E.g. `new-repo-name-from-template`

Next clone your new repository, generated from the template. Do not forget to replace url with url of the new repository:

```sh
git clone https://github.com/<your github handle>/<new-repo-name-from-template>.git
```

### Install uv if not already installed

- Install `uv` following the upstream instructions: <https://docs.astral.sh/uv/getting-started/installation/>

### Install Just for command invocation

If `just` is not yet installed. Install with (on osx)

```sh
brew install just
```

or on Ubuntu Linux:

```
sudo apt update
sudo apt install just
```

or on other platforms:

[Installation instructions for just on other plafforms](<https://github.com/casey/just?tab=readme-ov-file#installation>)

## Initial setup of the project

Change directory into the new cloned directory (Replace new-repo-from-template with the name of your repository):

```sh
cd new-repo-name-from-template
```

### Optional: Provide logfire token for logging in the eu cloud

If you want to inspect the logging via the logfire project site, you need to provide the logfire token. If no token is provided, no logging is sent to the cloud and only logging is emmited on the command line output.

Get your logfire token (get it here [https://logfire.pydantic.dev/docs/how-to-guides/create-write-tokens/](https://logfire.pydantic.dev/docs/how-to-guides/create-write-tokens/)), copy the .env.example to .env and fill in value for  LOGFIRE_TOKEN.
The app calls `logfire.configure(send_to_logfire='if-token-present')`, so nothing
is sent to Logfire unless you provide credentials.

## Test if everthing works

Check the code quality with the configured pre-commit hooks by running the command `just check`:

```sh
> just check
# Run pre-commit hooks against all files
uv run pre-commit run --all-files
check for case conflicts.................................................Passed
check for merge conflicts................................................Passed
check toml...............................................................Passed
check yaml...............................................................Passed
check json...........................................(no files to check)Skipped
pretty format json...................................(no files to check)Skipped
fix end of files.........................................................Passed
trim trailing whitespace.................................................Passed
ruff check...............................................................Passed
ruff format..............................................................Passed
ty.......................................................................Passed
uv audit.................................................................Passed
```

Test the code by issuing command `just test`:

```sh
> just test
uv run -m pytest -q
.
1 passed in 0.01s
```

Run the application entry point:

```sh
> just run
```

You can pass arguments through to the console script by adding them after `just run`:

```sh
> just run --help
```

Since the justfile starts with `set dotenv-load`, the environment variables defined in the `.env` file are loaded before
the python program is run. The python program will also run if the LOGFIRE_TOKEN environment variable is not set but no logging on pydantic endpoint will be done.

You should see this output from running `just run` on the commandline:

```sh
uv run python-minimal-boilerplate
15:12:23.707 application.startup
Hello from python-minimal-boilerplate!
```

### Use an agent to create your project

Codex, Google Antigravity (`agy`), and Claude Code 2.1.277 or later can read the shared repository instructions in `AGENTS.md`. Claude Code reads it by default when there is no local or project `CLAUDE.md` in the current directory or its parents. See the [Claude Code instructions guide](https://code.claude.com/docs/en/memory#agentsmd) for its project instruction settings.

The setup workflow lives in `.agents/skills/minimal-python-boilerplate/SKILL.md`. Codex and Antigravity discover it there. Claude Code discovers it through the `.claude/skills` symlink. If the skill is missing from the list, as can happen on Windows checkouts with symlinks disabled, ask the agent to read the `SKILL.md` file directly.

Ask your agent to turn the template into the Python application or library you need. The skill guides the agent through project naming, package layout, dependencies, tests, documentation, and final checks.

### Build documentation

Configure the site name, description and author in [zensical.toml](./zensical.toml):

```toml
[project]
site_name = "your-project-name"
site_description = "Description of your python project"
site_author = "Your Name"
```

Generate the static documentation with zensical:

```sh
just docs
```

The rendered site is written to the `site/` directory. Builds fail on warnings,
including broken internal links and anchors. After upgrading Zensical, clear
its build cache with `just docs --clean`.

Preview the site with automatic reload:

```sh
just docs-serve
```

Open `http://localhost:8000` in your browser. Before publishing, set `site_url`
in `zensical.toml` to the deployment URL. Enable `navigation.instant` only after
setting that URL, as required by [Zensical](https://zensical.org/docs/setup/navigation/#instant-navigation).

### View documentation for the package

Zensical's built-in `api-autonav` support discovers modules in
`src/python_minimal_boilerplate/` and adds generated pages to the API Reference
navigation section. Update the `modules` and handler `paths` settings in
`zensical.toml` if you rename or move the package.

The `mkdocstrings-python` handler renders signatures, docstrings, and source
listings. Keep that dependency: Zensical replaces the MkDocs plugin integration,
but still uses the Python handler. MkDocs remains an indirect dependency of
mkdocstrings. See [Zensical's compatibility guide](https://zensical.org/docs/compatibility/mkdocs/plugins/).

Dependency resolution uses a seven-day cooldown by default. The latest release
update explicitly exempts Ruff, Ty, Zensical, its UI package, and `uv_build` through
`tool.uv.exclude-newer-package` in `pyproject.toml`. Remove those exceptions to
restore the cooldown for all packages once the selected releases are old enough.

## Just recipes

Run `just` (or the default alias `just --list`) to see every command that ships with the template:

```sh
> just
Available recipes:
    run *args

    [docs]
    docs *args
    docs-serve *args

    [lifecycle]
    clean        # Remove temporary files
    install      # Ensure project virtualenv is up to date
    update       # Update dependencies

    [qa]
    check *args
    lint *args
    test *args
    typing *args
```

Each recipe is meant for a specific moment in your workflow:

- `run`: Executes the `python-minimal-boilerplate` console script with `uv run` and forwards any extra arguments. Use this to exercise the main entry point locally once dependencies are synced.
- `docs`: Builds documentation with Zensical in strict mode. Run after updating docstrings or documentation.
- `docs-serve`: Previews the documentation locally with automatic reload.
- `clean`: Deletes build and cache artifacts (`.venv`, `.pytest_cache`, `.ruff_cache`, `.uv-cache`, `__pycache__`, `*.egg-info`). Reach for this if tooling behaves strangely or you want a fresh workspace before packaging or committing.
- `install`: Runs `uv sync --dev`, regenerates `pylock.toml`, and installs the pre-commit hooks. Use after cloning or when dependencies change.
- `update`: Runs `uv lock --upgrade` to refresh `uv.lock` to the latest allowed versions and re-exports `pylock.toml`. Follow up with `just install`, `just check`, and `just test` to confirm upgrades are safe.
- `test`: Invokes `uv run -m pytest -q`. Run it before pushing or whenever you change behavior covered by the test suite.
- `lint`: Runs Ruff with `--fix` so formatting and autofixable lint issues are corrected. Helpful during development to keep style consistent.
- `typing`: Performs type checking with Ty. Use it when changing interfaces or touching typed modules.
- `check`: Runs the configured pre-commit hooks against all files. Ideal for pre-commit validation or CI parity.
