# Fysik Lab

Repository for physics laboratory exercises, experiments, calculations and analysis.

## 1. Environment setup

This project uses **Conda** to manage its Python environment and dependencies.

### Create the environment

The project uses `environment.yml` to keep track of the required Python version and packages.

Create the environment:

```powershell
conda env create -f environment.yml
```

### Activate the environment

```powershell
conda activate fysik-lab
```

## 2. Updating the environment

Whenever `environment.yml` changes or new dependencies are added, synchronize your local environment:

```powershell
conda env update -f environment.yml --prune
```

The `--prune` option removes packages that are no longer specified in the environment file.

## 3. Project structure



## 4. Git and environment files

The following files should be committed to GitHub:

| File | Purpose |
|---|---|
| `environment.yml` | Defines Python version and project dependencies |
| `README.md` | Project documentation |
| `.gitignore` | Excludes unnecessary local files |

