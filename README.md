# skills

Aggregated agent skills repositories linked via Git submodules.

## Linked Repositories

| Directory | Upstream | Branch |
| --- | --- | --- |
| [`tstack`](./tstack) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) | `main` |
| [`pstack`](./pstack) | [backnotprop/pstack](https://github.com/backnotprop/pstack) | `main` |
| [`mattpocock-skills`](./mattpocock-skills) | [mattpocock/skills](https://github.com/mattpocock/skills) | `main` |

## Usage

### Clone with submodules

```bash
git clone --recurse-submodules https://github.com/Droyder7/skills.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### Update submodules manually

Pull the latest commits from each upstream repository's `main` branch:

```bash
git submodule update --remote --merge
```

## Automated Sync

The [Update Submodules workflow](./.github/workflows/update-submodules.yml) runs daily (and can be triggered manually via `workflow_dispatch`) to advance submodules to the latest upstream `main` commits when changes are available.
