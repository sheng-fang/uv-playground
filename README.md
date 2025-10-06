# uv-playground
A simple project to play with uv.

# Install uv
macos and linux:  
`curl -LsSf https://astral.sh/uv/install.sh | sh`


# Game starts
## Init project by uv 
`uv init --python 3.11`  
This cmd creates pyproject.toml, main.py, and .python-version

## Add dependencies
### Add packaged to default dependency
`uv add numpy requests`

### Add package to groups
`uv add isort black --dev`  
`uv add pandas --group analyser`


## Execute script
`uv run python main.py`


## Update lock file
`uv lock`: Regenerate and update the uv.lock file based on the version ranges in pyproject.toml.
`uv lock --check`: Verify that the uv.lock file matches the pyproject.toml dependencies.

## Sync the env
The `uv sync` command ensures the installed packages in your .venv perfectly match the versions specified in your uv.lock file.

`uv sync`:Ensure the project's virtual environment is synchronized with uv.lock.  
`uv sync --locked`: Attempt to sync, but fail if the uv.lock file is outdated or doesn't match pyproject.toml. This is often used in CI/CD pipelines to enforce reproducibility.


## Upgrade Dependencies

Use the `uv up` (or `uv upgrade`) command to update specific or all dependencies to the latest version that still satisfies the constraints in your pyproject.toml, and update the lockfile.

`uv up requests`: Upgrade the requests package. This updates uv.lock and installs the new version in the .venv.  
`uv up --all`: Upgrade all project dependencies.


## Add and Remove a Development Dependency

Use development dependencies to add tools that aren't needed for the final application, like linters (ruff) or testing frameworks (pytest).

`uv add --dev ruff`: Install ruff and add it to the [project.optional-dependencies].dev table in pyproject.toml.  
`uv run ruff check .`: Run the linter using uv run.  
`uv remove --dev ruff`: Uninstall ruff from the environment and remove it from pyproject.toml.


## Install env 
In product, no env is cloned. Let's install or sync what we need.

When you run uv sync:

- It always installs the packages in the main [project.dependencies] section.
- It does not install any packages from optional groups ([project.optional-dependencies] or [tool.uv.dependency-groups]) unless you explicitly specify them.

The only optional group that is often installed by default is the implicit dev group, but you can easily control this.

### Install project dependencies + dev group
`uv sync`

### Install only project dependencies
`uv sync --no-default-groups`

## Install project dependencies and certain groups
`uv sync --group dev`

### Install certain groups
`uv sync --group analyser --no-group dev`


