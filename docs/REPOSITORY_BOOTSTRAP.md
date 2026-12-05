# Repository bootstrap — 5 December 2026

## Repository state at handover

- Repository: `sachinmandal380-png/Maya`
- Default branch: `main`
- Initial repository size: 0 KB (empty repository)
- Initial commit: `50a46c708b35911517efa4c75e590247282f5f08`
- Work branch: `work/v0.17.0-repository-baseline`
- Packaged source baseline available locally to the development workflow: Maya v0.16.2

## Important source-import boundary

The v0.16.2 archive contains 114 files and approximately 449 KB of uncompressed file content. It is a local package artifact, not a Git commit. The GitHub repository connector available for this task can create and update UTF-8 text files, but it cannot transfer a local ZIP or recursively push a local working tree. Consequently, the package has **not** been represented as imported source in this repository.

Do not add placeholder application directories or mark source import complete. Import the actual project tree using a normal Git client, then review the resulting tree and commit SHA.

## Recommended source import

From a machine that has the v0.16.2 archive:

1. Extract `Maya_Consolidated_Development_v0.16.2.zip`.
2. Open the extracted `Maya_Project_Foundation` directory.
3. Set this repository as the Git remote.
4. Fetch and rebase or merge the repository's initial commit before pushing.
5. Push to a dedicated import branch, not directly to `main`.
6. Confirm that no `.env`, access token, key, database dump or personal file is included.
7. Open a pull request and run CI.

Example commands (run from the extracted project directory):

```powershell
git init
git branch -M import/v0.16.2
git remote add origin https://github.com/sachinmandal380-png/Maya.git
git add .
git commit -m "chore: import Maya v0.16.2 development baseline"
git fetch origin
git rebase origin/main
git push -u origin import/v0.16.2
```

If the extracted project already contains a Git repository, inspect its remote and history first. Do not overwrite an existing history or use force push to solve a rejected push.

## After source import

- Verify the expected API, web, desktop, packages, migrations, tests, scripts, docs and workflow directories exist.
- Run secret scanning and inspect tracked files.
- Run backend unit tests and PostgreSQL migration tests.
- Run the frontend build with the lockfile.
- Only then update the project status from "source import pending" to "imported and verified".
