# Git Mastery Project

## Overview

This project demonstrates practical Git version control and GitHub collaboration workflows. It was developed as a hands-on exercise to understand how developers manage source code, track changes, work with branches, resolve merge conflicts, and collaborate through remote repositories.

The project uses a small Bash-based repository to demonstrate essential Git operations, alongside a separate open-source contribution exercise using GitHub.

## Objectives

The objectives of this project are to demonstrate the ability to:

- Initialise and configure a Git repository.
- Stage and commit changes selectively.
- Create and manage feature branches.
- Merge branches into the main branch.
- Identify and resolve merge conflicts.
- Connect local repositories to remote GitHub repositories.
- Fork and clone an existing repository.
- Push feature branches and submit Pull Requests.
- Maintain repository hygiene using `.gitignore`.
- Create and publish annotated Git tags.

## Tools and Technologies

- **Git:** Version control and source code management.
- **GitHub:** Remote repository hosting and collaboration.
- **Ubuntu Linux:** Development environment.
- **Bash:** Shell scripting.

## Repository Structure

```text
git-workflow-miniproject/
├── .gitignore
├── README.md
└── scripts/
    ├── hello.sh
    └── system-info.sh
```

### Project Files

| File | Description |
|---|---|
| `README.md` | Project documentation and workflow explanation. |
| `scripts/hello.sh` | Introductory Bash script. |
| `scripts/system-info.sh` | Bash script for displaying system information. |
| `.gitignore` | Excludes temporary and local files from Git tracking. |

## 1. Repository Setup and Initial Commits

The project began by creating a local Git repository and configuring Git identity.

```bash
git init
git config user.name "Iriase-Abumen"
git config user.email "Iriaseabumen1@gmail.com"
```

The default branch was configured as `main`.

Project files were staged and committed separately to demonstrate selective staging and meaningful commit messages.

Initial commits:

| Commit | Description |
|---|---|
| `043861f` | Add project overview and objectives |
| `d23decb` | Add introductory shell script |
| `1b29d6b` | Add system information script |


## EVIDENCE
<img width="1000" height="1153" alt="Configuring Git identity" src="https://github.com/user-attachments/assets/9520727b-ab5c-4fdc-bda4-ac05c511ed40" />

## 2. Branching and Merging

Feature branches were created to isolate development work from the main branch.

For example:

```bash
git switch -c feature/system-info
```

The system information script was developed and committed on the feature branch before being merged into `main`.

The merge was completed using:

```bash
git switch main
git merge feature/system-info
```

This demonstrated how Git supports independent development and integration of features.

## EVIDENCE
<img width="1000" height="1153" alt="Branching and Isolation" src="https://github.com/user-attachments/assets/b4335888-9513-4e10-9da0-2e1e8ff43e84" />

## 3. Merge Conflict Resolution

A deliberate merge conflict was created by modifying the same section of `README.md` independently on the `main` and `feature/conflict-demo` branches.

Git identified the conflicting changes during the merge.

The conflict was resolved manually by:

1. Opening the affected README file.
2. Reviewing both versions of the conflicting content.
3. Selecting and combining the intended changes.
4. Removing Git conflict markers.
5. Staging the resolved file.
6. Committing the merge resolution.

The resulting merge commit was:
<img width="1000" height="1153" alt="Merging and conflict resolution 2" src="https://github.com/user-attachments/assets/35c5b6d1-0daa-4646-b7fa-24bd2b850c73" />

`bd59b0b` — `merge: resolve README project status conflict`

This exercise demonstrated how to identify, understand, and resolve conflicting changes during collaborative development.

## EVIDENCE
<img width="1000" height="1153" alt="Merging and conflict resolution 1" src="https://github.com/user-attachments/assets/38fc166f-c90a-4a98-b745-5531771f2b03" />


## 4. Remote Repository and GitHub Synchronisation

The local project was connected to its GitHub repository using a remote named `origin`.

```bash
git remote add origin https://github.com/Iriase-Abumen/git-workflow-miniproject.git
git push -u origin main
```

Subsequent changes were pushed to GitHub to keep the remote repository synchronised with the local project.

**Main project repository:**

[GitHub – git-workflow-miniproject](https://github.com/Iriase-Abumen/git-workflow-miniproject)

## 5. Remote Collaboration: Fork and Pull Request

A separate open-source contribution exercise was completed using GitHub's public `octocat/Spoon-Knife` repository.

The exercise involved:

1. Forking the original Spoon-Knife repository.
2. Cloning the personal fork locally.
3. Configuring `origin` and `upstream` remotes.
4. Creating a feature branch named `feature/update-readme`.
5. Updating the README documentation.
6. Committing the changes.
7. Pushing the feature branch to the personal fork.
8. Submitting a Pull Request to the original repository.

**Contribution details**

- Original repository: [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife)
- Personal fork: [Iriase-Abumen/Spoon-Knife](https://github.com/Iriase-Abumen/Spoon-Knife)
- Feature branch: `feature/update-readme`
- Commit: `220f611`
- Pull Request: [#42718 – Explain fork and contributor workflow](https://github.com/octocat/Spoon-Knife/pull/42718)

The Pull Request was submitted for review. Its creation demonstrates the contribution workflow; it is not presented as a merged contribution.

## EVIDENCE
<img width="1000" height="1153" alt="forking" src="https://github.com/user-attachments/assets/3a0f862c-c321-4819-8454-9cd2875d7492" />
<img width="1855" height="843" alt="Pull Request 1" src="https://github.com/user-attachments/assets/823fc1a8-6f32-47c8-854c-9b9e699ea71f" />


## 6. Repository Hygiene with .gitignore

A `.gitignore` file was created to prevent temporary files, local configuration files, and unnecessary generated content from being tracked.

Some of the excluded patterns include:

```gitignore
.env
.env.*
*.log
*.tmp
*.temp
__pycache__/
*.pyc
node_modules/
dist/
build/
.vscode/
.DS_Store
Thumbs.db
```

The ignore rules were tested using temporary files and the following commands:

```bash
git status --short
git status --ignored --short
git check-ignore -v .env
```

The test confirmed that Git correctly ignored the specified files and directories.

## EVIDENCE
<img width="1000" height="1153" alt="GITIGNORE" src="https://github.com/user-attachments/assets/f976ce9c-0255-4bb9-b3f3-714db93843bc" />

## 7. Versioning and Release Tagging

An annotated Git tag was created to mark the first completed version of the project.

```bash
git tag -a v1.0.0 -m "First complete Git workflow mini project"
git push origin v1.0.0
```

**Release tag:** `v1.0.0`

**Release commit:** `fabe131`

The tag provides a reference point for the completed project version.

## 8. Verification Commands

The following commands were used to inspect repository status, branches, commit history, remotes, and tags.

```bash
git status
git branch -vv
git remote -v
git log --oneline --decorate
git tag -n
```
## EVIDENCE
<img width="1000" height="1153" alt="Final" src="https://github.com/user-attachments/assets/a6639d72-a250-4471-8018-817ad31491e9" />

These commands help verify that changes are committed, branches are maintained correctly, remote repositories are configured, and release tags are available.

## Conclusion

This project provided practical experience with essential Git and GitHub workflows, from local repository initialisation to remote collaboration and version tagging.

Through hands-on exercises, I gained experience in managing branches, resolving merge conflicts, synchronising repositories, maintaining repository hygiene, and contributing to an existing open-source project through a Pull Request.

The project represents a practical foundation for using Git in software development and collaborative engineering environments.
