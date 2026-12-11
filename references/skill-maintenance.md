# Skill Maintenance

This portable source package contains text instructions and references only.
It does not bundle Python runtimes, compiled libraries, document samples, or validation tools.

## Optional validation dependency

PyYAML is needed only for frontmatter validation, not for reading this skill.
Use a separate virtual environment for development:

```text
python -m venv .venv
python -m pip --python .venv install -r requirements-dev.txt
```

If the installed pip does not support `--python`, activate the virtual environment
using the command appropriate to the operating system, then run
`python -m pip install -r requirements-dev.txt`.

## Validation

If Codex skill-creator tooling is available locally, run its `quick_validate.py`
against this folder using Python UTF-8 mode and the environment containing PyYAML.
Locate the tooling in the current installation; do not assume a maintainer's local path.
The validator is not bundled in this package.

Also check that all linked references exist, no project-specific facts or credentials
are included, and no environment-specific paths have entered the release.
Formatting defaults are configurable preferences; procurement requirements take precedence.

## Preparing a public release

Release only reviewed skill instructions, references, and necessary source files.
Exclude actual procurement files, supplier evidence, generated bids, signatures, seals,
personal data, secret files, dependency directories, caches, and version-control history.
Review the exact archive contents before publishing; ignore rules do not protect
files dragged into a website upload form.
