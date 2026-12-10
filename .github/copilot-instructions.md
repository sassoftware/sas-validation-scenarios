# Copilot Instructions for sas-validation-scenarios

## Project Overview

This is a **framework repository** (not scenario content). It contains the execution engine for running automated validation tests against **SAS Viya 4** applications. The framework is separated from scenario plugins to allow independent releases and clear ownership boundaries.

**Key architecture:**
- **Framework role:** Builds and executes workloads, gathers results, manages CLI, handles Kubernetes deployment
- **Plugin role:** Scenario content (tests, data, resources) lives in separate plugin repos (e.g., `sas-validation-scenarios-platform`, `sas-validation-scenarios-risk`)
- **Test execution:** Powered by [Locust](https://locust.io/) with Playwright for UI-driven tests and SAS Viya CLI for command-line tests
- **Deployment:** Primarily Kubernetes-based, with optional local single-machine execution

## Repository Structure

```
framework/
  python/                    # Main CLI and execution engine
    scenario_package/        # Core package (cli.py, loader.py, config.py, etc.)
    templates/               # Jinja2 templates for K8s manifests and scripts
    createWorkloadDefinitions.py    # Generates test execution scripts
    createRunScenarioConfig.py      # Scenario configuration generation
    frameworkLib.py          # Shared framework utilities
    ...
  bash/                      # Shell helpers (not in package)
  locust-k8s/                # Kubernetes-specific Locust deployment
  images/                    # Container images for K8s execution
  archive/                   # Legacy setup scripts (deprecated post-2.0)

tests/
  fixtures/                  # Test data (e.g., helloviya-simple plugin)
  test_*.py                  # Unit tests using unittest (Python 3.9+)
  test_plugins.py           # Plugin discovery and validation
  test_discovery.py         # Package enumeration
  test_local_execution.py   # Local Locust runs
  ...

documentation/
  INTRODUCTION.md           # What validation scenarios are
  BEFORE-YOU-START.md       # Execution modes (Kubernetes vs. local)
  GETTING-STARTED-*.md      # Setup guides for each mode
  SCENARIOS-GUIDE.md        # How scenarios are structured
  TROUBLESHOOTING.md        # Common issues and fixes
  RESOURCES-SETUP.md        # Resource/data loading
  ResultsAnalysis.md        # Interpreting test results
```

## Build, Test, and Lint

### Installation

```bash
# Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate  # on macOS/Linux
# .venv\Scripts\activate  # on Windows

# Install in editable mode with all dependencies
python3 -m pip install --upgrade pip
python3 -m pip install -e .

# Optional: install local execution dependencies (Locust, Playwright)
python3 -m pip install -e '.[local]'
```

### Running Tests

Tests use Python's built-in `unittest` framework. All test files start with `test_` and live in the `tests/` directory.

```bash
# Run all tests
python3 -m unittest discover tests -v

# Run a specific test module
python3 -m unittest tests.test_discovery -v

# Run a single test case
python3 -m unittest tests.test_discovery.InstalledPackagesTests.test_packages_are_enumerated_and_sorted -v

# Run with minimal output
python3 -m unittest discover tests
```

**Note:** Some tests depend on installed dependencies. If you see `ModuleNotFoundError` (e.g., `typer`, `kubernetes`), ensure the venv is activated and dependencies are installed (`pip install -e .`).

### Linting and Type Checking

This project does not currently enforce linting or type checking in CI. When working with Python code:
- Follow PEP 8 conventions
- Use meaningful variable and function names
- Document complex logic with comments

## Architecture and Key Patterns

### Plugin System

The CLI discovers and manages scenario plugins through a provider-based architecture:

- **Plugin sources:** GitHub releases, GitLab releases (configurable in `scenario-repositories.yaml`)
- **Plugin layout:** Each plugin is a tarball with `release-manifest.yaml`, scenarios, workload definitions, and resources
- **Installation:** Plugins unpack to `~/.cache/sas-validation/packages/<repo>/<plugin>-<version>/` by default
- **Discovery:** `installed_packages()` in `loader.py` scans the installation directory and loads manifest metadata

**Key files:**
- `installer.py` – Download and unpack plugins
- `loader.py` – Enumerate and validate installed plugins; resolve workload definitions
- `plugins.py` – Helper functions for version matching and filtering
- `manifest.py` – Parse and validate `release-manifest.yaml` and `scenario-config.yaml`

### Configuration Management

- **Main config:** `sas-validation.yaml` (user-provided; template at `sas-validation.yaml.template`)
- **Repository config:** `scenario-repositories.yaml` (aliases and credentials for plugin sources)
- **Framework defaults:** `framework/framework-defaults.yaml` (fallback values)
- **Scenario defaults:** Each plugin's `scenario-config.yaml` (execution mode, test entrypoints, dependencies)

Loading order: user config → repository config → defaults. Use `load_scenario_package_defaults()` and `load_repository_config()` in `config.py`.

### Workload Generation

Workload generation is a two-phase process:

1. **Resolution phase:** Read plugin scenario and workload definitions; validate test entrypoints exist
2. **Generation phase:** Render Jinja2 templates with scenario metadata to produce:
   - Kubernetes manifests (K8s YAML, secrets, ConfigMaps)
   - Locust Python scripts with test code
   - Shell scripts for execution and resource setup

**Key functions:**
- `createWorkloadDefinitions.py` – Main generation script; calls scenario-specific plugins
- `createRunScenarioConfig.py` – Builds test runner configuration
- Templates in `framework/python/templates/` – K8s manifests, Dockerfile, run scripts

### Execution Modes

- **Kubernetes mode** (default): Submits workload to cluster; monitors with `kubectl`; collects logs and results
- **Local mode** (`run --local`): Uses Locust directly on the client machine; no cluster needed; supports `--headed` for browser debugging

Switch modes via `execution-targets` in `scenario-config.yaml`.

## Conventions and Key Details

### File and Directory Names

- Configuration files: YAML format, plain English names (e.g., `sas-validation.yaml`, `scenario-repositories.yaml`)
- Test files: Prefix `test_`, suffix `.py` (e.g., `test_discovery.py`)
- Generated artifacts: Namespaced under `generated/` per workload; timestamps used for backups
- Scenario directories: Kebab-case IDs (e.g., `helloviya-simple`, `sas-data-ai-studio`)

### Python Module Organization

```
scenario_package/
  __init__.py           # Package entry point
  cli.py                # Typer CLI app; delegates to subcommands
  config.py             # Configuration loading (deepmerge for YAML)
  credentials.py        # Token resolution for private repos
  loader.py             # Plugin discovery and workload resolution
  manifest.py           # Manifest parsing and validation
  installer.py          # Plugin download and installation
  plugins.py            # Plugin filtering and version matching
  providers.py          # Repository adapters (GitHub, GitLab)
  local_processes.py    # Subprocess management for `run --local`
  preflight/            # Environment checks (HTTP, Kubernetes, local)
    http.py             # HTTP connectivity tests
    __init__.py         # Main preflight orchestration
```

Each module is relatively self-contained; import carefully to avoid circular dependencies.

### CLI Structure

The CLI uses Typer for command hierarchy. Main command groups:
- `plugins` – Install, list, validate, uninstall plugins
- `workloads` – List available workloads
- `scenarios` – List available scenarios
- `users` – Load test credentials into Kubernetes
- `auth` – Check which token source is active for private repos
- `preflight` – Environment readiness checks
- `run` – Generate and execute workloads

Each group's implementation is inline in `cli.py` or delegated to modules like `installer.py` and `local_processes.py`.

### Error Handling

Custom exceptions defined in relevant modules:
- `ManifestError` (manifest.py) – Invalid YAML or missing required fields
- `InstallError` (installer.py) – Plugin download/unpack failures
- `ProviderError` (providers.py) – Repository connectivity issues
- `CredentialError` (credentials.py) – Token resolution failures

Error messages are user-facing; include context (file path, field name, suggestion).

### Versioning and Branching

- **sas-validation-scenarios (this repo):** Branches 2026.01–2026.07 follow legacy model; development moves to single "2.0" branch after 2026.07
- **Plugins:** Each plugin repo follows its own release cycle and cadence branches (e.g., `2026.09`, `2026.08`)
- **Version format:** `YYYY.MM[.patch]`, e.g., `2026.09`, `2026.09.1`

## Testing Strategy

### Test Organization

- **Unit tests:** Most tests in `test_*.py` are unit tests using fixtures (small plugin tarballs in `tests/fixtures/`)
- **Integration tests:** Some tests spawn subprocesses (e.g., `test_local_execution.py`) or interact with K8s mocks
- **Fixtures:** Pre-built minimal plugins in `tests/fixtures/` to avoid external dependencies during CI

### Common Test Patterns

```python
import unittest
from pathlib import Path

FIXTURE = Path(__file__).parent / "fixtures" / "helloviya-simple"

class MyTests(unittest.TestCase):
    def test_something(self):
        # Use FIXTURE as a minimal plugin
        self.assertEqual(expected, actual)

if __name__ == "__main__":
    unittest.main()
```

### Running Specific Tests

```bash
# All tests
python3 -m unittest discover tests -v

# A module
python3 -m unittest tests.test_plugins -v

# A test class
python3 -m unittest tests.test_discovery.InstalledPackagesTests -v

# A single test
python3 -m unittest tests.test_discovery.InstalledPackagesTests.test_packages_are_enumerated_and_sorted -v
```

## Important Notes for Development

### Virtual Environment

**Always activate the venv before running any command:**
```bash
source .venv/bin/activate
```

Environment state (installed packages, PATH) does not persist across shell sessions or commands without explicit activation.

### Dependency Management

- **Main dependencies:** `pyproject.toml` under `[project] dependencies`
- **Optional (local execution):** `[project.optional-dependencies] local` includes Locust, Playwright, python-dotenv
- **Install:** `pip install -e .` (editable mode) or `pip install -e '.[local]'` (with extras)
- **Never commit:** Real credentials, tokens, or kubeconfig files; use environment variables or gitignore

### Configuration Discovery

The CLI searches for `sas-validation.yaml` and `scenario-repositories.yaml` in the current directory and parent directories. This allows commands to work from subdirectories. Override with global options:

```bash
sas-validation --config /path/to/config.yaml --repositories /path/to/repos.yaml <command>
```

### Kubernetes and Cloud Context

- **KUBECONFIG:** Set via environment variable if not at default `~/.kube/config`
- **Namespace:** Configured in `sas-validation.yaml` under `execution.namespace`
- **Image registries:** Dockerfile and image references in workload generation may require private registry credentials

### Locust and Playwright for Local Runs

- **Locust:** Coordinates multiple "user" processes; each runs a Playwright or CLI test scenario
- **Playwright:** Automates browser interactions (login, clicks, form submission)
- **Chromium browser:** Downloaded automatically on first use; can be pre-installed
- **Headless mode:** Default; `--headed` opens visible browsers (impractical above ~3 users)

## Documentation References

- **Overview & Concepts:** `documentation/INTRODUCTION.md`
- **Setup & Execution:** `documentation/BEFORE-YOU-START.md`, `documentation/GETTING-STARTED-*.md`
- **Scenario Structure:** `documentation/SCENARIOS-GUIDE.md`
- **CLI Quick Reference:** `CLI-CHEATSHEET.md` (in repo root)
- **Contributing:** `CONTRIBUTING.md`
- **Quick Troubleshooting:** `documentation/TROUBLESHOOTING.md`

## Related Repositories

- **Platform Scenarios Plugin:** `github.com/sassoftware/sas-validation-scenarios-platform` (default plugin for version 2026.09+)
- **Risk Scenarios Plugin:** `github.com/sassoftware/sas-validation-scenarios-risk`
- **Fraud Scenarios Plugin:** `github.com/sassoftware/sas-validation-scenarios-fraud`
