# Coding Guidelines
## Motivation

Maintaining consistent coding style is essential for creating readable, debuggable, and maintainable code. These guidelines promote collaborative development practices that make code accessible to all team members.

### Foundational Guidelines

**C/C++:** We follow the coding guidelines developed by Stroustrup and Sutter as our foundation.

**Python:** All Python code should adhere to the [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide.

Both foundational guidelines are comprehensive. When specific topics aren't addressed in this document, defer to these established standards.

### Application Philosophy

These are **guidelines, not strict rules**. Rather than prohibiting specific patterns or features, we describe best practices suitable for most situations. When you need to deviate from these guidelines, carefully consider your approach and document your reasoning in the code.

### Consistency is Key

**Most importantly: be consistent.** Follow these guidelines whenever possible. However, when editing existing code written by others, match the established conventions in that codebase.

## Pre-commit

Pre-commit is a tool used to automate code formatting for easy reading, allowing reviewers to focus on architecture rather than simple nitpicks.

### Installing pre-commit

Verify pre-commit is installed:
```bash
$ pre-commit --version
pre-commit 3.6.2
```

If using python virtual environments, activate your environment to use pre-commit.

Then run `pre-commit install` to set up the git hook scripts (must be run inside the repo):
```bash
$ pre-commit install
pre-commit installed at .git/hooks/pre-commit
```

Now `pre-commit` will run automatically whenever you run `git commit`.

When `pre-commit` edits your files, you'll need to add those changes to your commit and commit again.

### Manually Running pre-commit

To manually run pre-commit on specific files:
```bash
$ pre-commit run --files <file>
```

Note: Run this command inside the directory containing the file.

### Formatting Exceptions

To exclude a section of Python code from formatting, wrap it with `# fmt: off` and `# fmt: on`:

```python
# fmt: off
custom_formatting = [
    0, 1, 2,
    3, 4, 5,
    6, 7, 8
]
# fmt: on
```

---