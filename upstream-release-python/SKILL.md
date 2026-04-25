---
name: upstream-release-python
description: Triggered when an upstream release for a Python project is requested, this skill will evaluate all the commits since last release and create a release in Github with the new features and bug fixes.
license: GPLv3.0-or-later
allowed-tools: Bash(git log:*) Bash(git checkout:*) Bash(git diff:*) Bash(git add pyproject.toml) Write(pyproject.toml) Read
compatibility: Requires curl, Github repository, semantic versioning, and access to the internet. May require `curl' or a MCP with support for creating releases in Github (like wtmcp).
metadata:
    author: Rafael Guterres Jeffman <rafasgj@gmail.com>
    version: "1.0.0"
---

## General instructions

**IMPORTANT**:
- **Always** access Github API using `curl`
- **CRITICAL** always display file list and commit message before actual commit and **wait for approval** of before starting the commit.
- **ALWAYS** use `--signoff` in the commit.
- Use `Assisted-by` if adding the AI agent as co-author.

**CRITICAL** The release title is **ALWAYS** `${project} ${version}`

## Pre-verification

- Ensure that the project has a Github workflow that uses `pypa/gh-action-pypi-publish`
- Ensure the current branch is the branch to create the release. Ask and **wait for confirmation**.

## Release Process

When a request for a new upstream release is made:

1. Search for all the commits since the last release
2. Create a **very succint** list of new features
3. Create a **very succint** list of bugs fixed
4. Create a **very succint** list of new dependencies
5. Create a list of authors and the number of commits for each author.
6. Bump the version of the project. If there's a `breaking change`, the major version should be increased, and the minor and patch versions, reset.
7. Create a branch for the release
8. Create a commit message for the bump version with the template:
```
release: ${project.name} version ${project.version}

New features:
{list of new features}

Bugs fixed:
{list of bugs fixed}

New dependencies:
{list of new dependencies}

Authors:
{list of authors}
```
9. Commit and tag with tag `v${version}`
10. Create a pull request on github for the changes and display the link for the user.
11. Remind user to merge the Pull Request and ask and **wait for confirmation**:
    1. Should agent wait merge and continue with the release?
    2. Should agent stop and be asked to create the release later.

## Create the Release

After user merge the release PR, create a new release using Github API. **Ask and wait for confirmation**.
