# GitHub Academy – Handbook Structure

**Project:** Sudosa Studios  
**Document:** Handbook Structure  
**Version:** 1.0  
**Status:** Initial structure approved

This document defines the official structure of the GitHub Academy handbook.

It serves as the central reference for creating, organizing, and maintaining all handbook chapters.

---

# Part I – Core Training

**Required for all developers**

The core training establishes the knowledge and practical skills every developer at Sudosa Studios should have.

## Level 1 – Understanding Version Control

### Module 01 – Introduction to Version Control
- What is version control?
- Why do software projects need version control?
- Problems with manual backups and file copies.
- Centralized vs. distributed version control.
- Benefits of using version control.

### Module 02 – Git vs. GitHub
- What is Git?
- What is GitHub?
- Differences between Git and GitHub.
- Local repositories vs. remote repositories.
- Other Git hosting platforms.
- GitHub Desktop, Terminal, and IDE integration.

### Module 03 – Repositories, Commits and History
- What is a repository?
- Local and remote repositories.
- What is a commit?
- Understanding snapshots and project history.
- The basic Git lifecycle.

### Module 04 – Your First GitHub Repository
- Creating a GitHub account.
- Navigating the GitHub interface.
- Creating a repository.
- Cloning a repository.
- Connecting a local project.
- Making and pushing the first commit.

## Level 2 – Working with Git

### Module 05 – The Git Workflow
- Working directory.
- Staging area.
- Local repository.
- Remote repository.
- Understanding the complete Git lifecycle.
- `git status`, `git add`, and `git commit`.
- Equivalent operations in GitHub Desktop.

### Module 06 – Branches and Branch Management
- What are branches?
- Why branches are necessary.
- Main and development branches.
- Feature and fix branches.
- Creating, switching, and deleting branches.
- Branch naming conventions.
- Understanding HEAD.

### Module 07 – Staging, Committing and Pushing
- Staged vs. unstaged changes.
- Selecting individual files and changes.
- Writing meaningful commit messages.
- Commit frequency and best practices.
- Pushing changes to GitHub.
- Reviewing commit history.

### Module 08 – Pulling and Synchronizing Changes
- Fetch vs. Pull.
- Synchronizing local and remote repositories.
- Tracking branches.
- Understanding outdated branches.
- Keeping local work up to date.

## Level 3 – Collaborative Development

### Module 09 – Working in a Development Team
- Feature branch workflow.
- Task ownership and responsibilities.
- Working with shared files.
- Communication and coordination.
- Development conventions.
- Avoiding conflicts through collaboration.

### Module 10 – Pull Requests
- What is a Pull Request?
- Creating a Pull Request.
- Understanding base and compare branches.
- Writing clear PR descriptions.
- Draft Pull Requests.
- Linking Issues.
- Reviewing and merging Pull Requests.
- Deleting merged branches.

### Module 11 – Code Reviews
- Why code reviews matter.
- Reviewing changed files and individual lines.
- Approving changes.
- Requesting changes.
- Providing constructive feedback.
- Reviewer responsibilities.
- Author responsibilities.

### Module 12 – Merge Conflicts
- What causes merge conflicts?
- Understanding conflict markers.
- Resolving conflicts in GitHub Desktop.
- Resolving conflicts in VS Code and Terminal.
- Testing after conflict resolution.
- Preventing avoidable conflicts.

### Module 13 – GitHub Issues and Project Management
- Creating and managing Issues.
- Assigning tasks.
- Labels and milestones.
- Issue templates.
- GitHub Projects and Kanban boards.
- Linking Issues and Pull Requests.
- Tracking development progress.

---

# Part II – Advanced Training

**Recommended for experienced developers and contributors with additional responsibilities**

## Level 4 – Advanced Git Operations

### Module 14 – Git Rebase vs. Merge
- Understanding Git Merge.
- Understanding Git Rebase.
- Differences between both approaches.
- Linear and non-linear history.
- Interactive Rebase.
- History rewriting and associated risks.

### Module 15 – Undoing Changes and Recovering Work
- Discarding unstaged changes.
- Unstaging files.
- Git Revert.
- Git Reset.
- Recovering deleted files.
- Understanding the Reflog.
- Recovering lost commits.
- Safe vs. destructive operations.

### Module 16 – Advanced Git Commands
- Git Stash.
- Git Cherry-pick.
- Git Log.
- Git Diff.
- Git Show.
- Git Blame.
- Git Tag.
- Git Clean.
- Useful command combinations.

### Module 17 – Git LFS and Binary Assets
- Why Git struggles with large binary files.
- What is Git LFS?
- Tracking files with Git LFS.
- Understanding `.gitattributes`.
- LFS pointer files.
- Storage and bandwidth considerations.
- Game development assets.
- Common Git LFS problems.

## Level 5 – GitHub Platform and Repository Management

### Module 18 – GitHub Actions and CI/CD
- Introduction to CI/CD.
- What is GitHub Actions?
- Understanding workflow files.
- YAML fundamentals.
- Events and triggers.
- Automated builds and tests.
- Pull Request checks.
- Understanding failed workflows.

### Module 19 – Repository Security and Permissions
- Repository roles and permissions.
- Teams and collaborators.
- Branch protection.
- Repository rulesets.
- Required reviews.
- CODEOWNERS.
- Secrets and credentials.
- Repository security practices.

---

# Part III – Additional Professional Topics

**Optional modules for deeper technical knowledge**

### Module 20 – Releases, Tags and Versioning
- Git tags.
- Semantic Versioning.
- GitHub Releases.
- Release notes.
- Stable and development versions.

### Module 21 – GitHub Discussions and Team Communication
- GitHub Discussions.
- Categories and announcements.
- Technical discussions.
- Documentation and decision tracking.

### Module 22 – Forks and External Contributions
- What is a Fork?
- Fork-based workflows.
- Contributing to external repositories.
- Upstream repositories.
- Synchronizing forks.

### Module 23 – Git Submodules and Monorepos
- Understanding Git Submodules.
- Managing external repositories.
- Submodule initialization and updates.
- Monorepo concepts.
- Advantages and disadvantages.

### Module 24 – Git Hooks and Automation
- What are Git Hooks?
- Client-side hooks.
- Server-side hooks.
- Automated checks.
- Commit validation.
- Workflow automation.

### Module 25 – Repository Maintenance and Administration
- Repository health.
- Managing branches.
- Cleaning up obsolete resources.
- Repository settings.
- Access management.
- Maintenance strategies.

---

# Part IV – Practical Training

Practical exercises are designed to reinforce the concepts introduced in the theoretical modules.

The exercises should be performed in a separate GitHub Academy practice repository.

Participants are explicitly encouraged to experiment, make mistakes, and learn how to recover from them.

## Practical Challenges

1. Create your first repository.
2. Make your first commit.
3. Create and manage branches.
4. Push and pull changes.
5. Create a Pull Request.
6. Review another developer's Pull Request.
7. Create a merge conflict.
8. Resolve a merge conflict.
9. Recover deleted files.
10. Undo an incorrect commit.
11. Work with Git LFS.
12. Complete a simulated team development workflow.

Exercises should include clear objectives, instructions, expected results, and recovery guidance where appropriate.

---

# Part V – Sudosa Studios Development Workflow

This part documents how the general Git and GitHub concepts are applied within Sudosa Studios.

### Topics
- Development philosophy and collaboration principles.
- Repository structure.
- Branching strategy.
- Branch naming conventions.
- Commit message conventions.
- Pull Request requirements.
- Code review expectations.
- Shared files and sensitive changes.
- Repository hygiene.
- Git LFS usage.
- Team communication and coordination.

The official Sudosa Studios development conventions and Git workflow documents are authoritative references for this section.

---

# Part VI – Reference and Appendices

### Appendix A – Essential Git Commands
A concise reference of frequently used Git commands.

### Appendix B – GitHub Desktop Reference
Common operations and their locations in GitHub Desktop.

### Appendix C – Terminal Reference
Common command-line workflows and examples.

### Appendix D – Common Errors and Solutions
Typical Git and GitHub problems with explanations and recovery steps.

### Appendix E – Glossary
Definitions of important Git and GitHub terminology.

### Appendix F – Best Practices
A collection of recommended development and collaboration practices.

### Appendix G – Security Checklist
Guidelines for protecting repositories, credentials, and project data.

### Appendix H – Pull Request Checklist
A checklist for authors and reviewers.

### Appendix I – Commit Message Examples
Examples of clear and meaningful commit messages.

### Appendix J – Learning Resources
Links to official documentation and additional learning material.

---

# Module Documentation Standard

Every handbook module should follow a consistent structure wherever applicable.

1. **Learning Objectives** – What participants should understand after completing the module.
2. **Introduction** – Why the topic matters.
3. **Theory** – Explanation of the underlying concepts.
4. **Terminology** – Important technical terms.
5. **GitHub Desktop** – Practical instructions using the graphical interface.
6. **Terminal / CLI** – Equivalent commands and explanations.
7. **Examples** – Realistic examples from software development.
8. **Common Mistakes** – Typical errors and how to avoid them.
9. **Best Practices** – Recommended approaches.
10. **Practical Exercise** – An optional or required task to apply the knowledge.
11. **Further Reading** – Relevant documentation and resources.

Not every module requires every section. The structure should support learning rather than create unnecessary documentation.

---

# Documentation Principles

- All official documentation must be written in English.
- Explain concepts in a beginner-friendly way without sacrificing technical accuracy.
- Introduce technical terminology before relying on it.
- Explain commands and their effects instead of providing command lists without context.
- Clearly identify destructive or potentially dangerous operations.
- Provide both GitHub Desktop and Terminal instructions where applicable.
- Use realistic examples relevant to software development.
- Follow the established Sudosa Studios conventions and Git workflow.
- Prefer official documentation as a reference.
- Keep documentation accurate, consistent, and maintainable.
