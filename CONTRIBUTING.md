# Contributors

# AI Usage Policy

> [!IMPORTANT]
>
> AI-generated code is allowed. What is **not** allowed is submitting code you do not understand. You are 100% responsible for every line, however it was produced.
>
> Local/cloud models got no experience of their own. 'A priory' they produce a lot of `belles-lettres` / `fluff` / `good intentions` / `Salon Blödsinn`, in some cases introduce critical errors.
>
> Check relevance & [TEST.md](./TEST.md) conformance before commiting those.

# 'Performance' baseline

[HEADLESS.md](./HEADLESS.md) suggests XFS-formatted disk to store VM zstd-compressed qcow2 files. XFS outperforms ext4 in computation & disk intensive tasks like `vscode` compilation (Windows Server 2012R2 or newer). zstd-compressed image displays lower CPU load than its zlib-compressed clone. Linux guest VM XFS-formatted disk placed on XFS-formatted host HDD performs faster as well, the difference is less noticeable though

# Pull requests (for contributors & collaborators)

### Before you start

- Search for existing discussions and PRs first - duplicates will likely be closed without questions.
- Configure a VM for semi-automated tests (check [HEADLESS.md](./HEADLESS.md), [TEST.md](./TEST.md))

### Preparing your PR

- (Optional) ask coding agent for review
- Test your changes:
  - [test-runner.sh](./test-runner.sh) must pass

### Review prompt

Perform a thorough, line-by-line and file-by-file review of the project in the current working directory.

**Constraints:**

- **Ignore these directories:** .git, .github, .zed, artix, home
- **Ignore these files:** .gitignore, CONTRIBUTING.md, gui, HEADLESS.md, LICENSE, SECURITY.md, TEST.md, weston-runner
- **Rules:** You have full read permissions to analyze the code line by line, but you must not modify any files. Do not overload the computer with irrelevant load or crush tests.

**Goal:**
Identify scripting bugs, security flaws (like injection or unquoted variables), and edge-case failures.

For every issue found, specify the file name, line numbers, a clear explanation of the Shell best practice violated, and a concrete example of the optimized code.

Dump review report to a `libvirt-backup_review_report.md` file.
