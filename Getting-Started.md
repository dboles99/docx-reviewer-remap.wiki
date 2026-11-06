# Getting Started

This page takes a stranger from a clean machine to a rewritten document and a way of seeing exactly which names changed and which did not. The second half matters more than the first, because the tool changes one attribute and the check shows the rest.

> **Before you rely on it:** only `w:author` is rewritten. `docProps/core.xml`, `w:initials`, and `w15:author` in `word/people.xml` are left as they were, so a name can survive in all three. The step "See what changed, and what did not" below makes this visible on a sample.

## What it needs

- Python 3.10 or later; every check recorded on this wiki ran on 3.12.10.
- Git, to clone the repository.
- Nothing else. The tool uses only the standard library, makes no network calls, and sends no telemetry.
- Tkinter, for the optional desktop window; it ships with most Python installers.

## Install and test

```bash
git clone https://github.com/dboles99/docx-reviewer-remap.git
cd docx-reviewer-remap
python -m venv .venv
.venv/bin/pip install -e ".[dev]"      # Windows: .venv\Scripts\pip install -e ".[dev]"
.venv/bin/python -m pytest -q          # Windows: .venv\Scripts\python -m pytest -q
```

Expected output, from a run on Windows with Python 3.12.10:

```text
..................                                                       [100%]
18 passed in 0.56s
```

## Make a sample document

The tests build their own documents in code, and a user without a tracked-changes file at hand can do the same. This script, run from any empty folder, writes `in/sample.docx` with tracked changes and a comment by "Alice Smith", one tracked change by "Bob Jones", a `word/people.xml` that lists Alice, and a `docProps/core.xml` that names her as creator and last editor. It is a minimal DOCX-shaped archive and not a file saved by Word.

```python
import zipfile
from pathlib import Path

W = "http://schemas.openxmlformats.org/wordprocessingml/2006/main"
W15 = "http://schemas.microsoft.com/office/word/2012/wordml"
XML = '<?xml version="1.0" encoding="UTF-8"?>'


def change(kind, i, author, text):
    tag = "w:ins" if kind == "ins" else "w:del"
    inner = "w:t" if kind == "ins" else "w:delText"
    return (f'<w:p><{tag} w:id="{i}" w:author="{author}" w:date="2026-01-01T00:00:00Z">'
            f"<w:r><{inner}>{text}</{inner}></w:r></{tag}></w:p>")


parts = {
    "[Content_Types].xml": XML + '<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">'
                                '<Default Extension="xml" ContentType="application/xml"/></Types>',
    "word/document.xml": XML + f'<w:document xmlns:w="{W}"><w:body>'
        + change("ins", 0, "Alice Smith", "one")
        + change("del", 1, "Alice Smith", "two")
        + change("ins", 2, "Bob Jones", "three")
        + "</w:body></w:document>",
    "word/comments.xml": XML + f'<w:comments xmlns:w="{W}"><w:comment w:id="0" w:author="Alice Smith" '
                               'w:initials="AS"><w:p><w:r><w:t>note</w:t></w:r></w:p></w:comment></w:comments>',
    "word/people.xml": XML + f'<w15:people xmlns:w15="{W15}"><w15:person w15:author="Alice Smith"/></w15:people>',
    "docProps/core.xml": XML + '<cp:coreProperties xmlns:cp="a" xmlns:dc="b">'
                               "<dc:creator>Alice Smith</dc:creator>"
                               "<cp:lastModifiedBy>Alice Smith</cp:lastModifiedBy></cp:coreProperties>",
}

Path("in").mkdir(exist_ok=True)
with zipfile.ZipFile("in/sample.docx", "w", zipfile.ZIP_DEFLATED) as z:
    for name, content in parts.items():
        z.writestr(name, content)
print("wrote in/sample.docx")
```

A second small script lists the places where names live in any DOCX; save it as `show_names.py`:

```python
import re
import sys
import zipfile

PATTERN = r'(?:w:author|w15:author|w:initials)="[^"]*"|<dc:creator>[^<]*|<cp:lastModifiedBy>[^<]*'
for path in sys.argv[1:]:
    print("==", path)
    with zipfile.ZipFile(path) as z:
        for name in z.namelist():
            found = re.findall(PATTERN, z.read(name).decode("utf-8"))
            if found:
                print(f"{name:20}", "  ".join(found))
```

## Run it

```bash
docx-reviewer-remap in --rules "Alice Smith=Reviewer 1" --output out
```

(Use the full path of the entry point in the virtual environment, `.venv/bin/docx-reviewer-remap` or `.venv\Scripts\docx-reviewer-remap`, if it is not on the PATH.) Expected output, with the audit-log path shortened:

```text
INFO Wrote audit log to <job folder>/docx-reviewer-remap-audit.json
INFO Remapping completed with no lingering reviewer identities.
```

Each line also carries a timestamp. The command exits with code 0, writes `out/sample.docx`, and writes the audit log next to the input documents, in `in/`. The summary inside the log reads:

```json
{"total_files": 1, "replacements": {"Alice Smith": 3}, "lingering": {}}
```

Three replacements, because Alice's name appears on two tracked changes and one comment. The `scan.reviewers` entry of the same log lists both names with their counts, `{"Alice Smith": 3, "Bob Jones": 1}`, so a run with `--dry-run` is a quick way to find every name that needs a rule.

## See what changed, and what did not

```bash
python show_names.py in/sample.docx out/sample.docx
```

```text
== in/sample.docx
word/document.xml    w:author="Alice Smith"  w:author="Alice Smith"  w:author="Bob Jones"
word/comments.xml    w:author="Alice Smith"  w:initials="AS"
word/people.xml      w15:author="Alice Smith"
docProps/core.xml    <dc:creator>Alice Smith  <cp:lastModifiedBy>Alice Smith
== out/sample.docx
word/document.xml    w:author="Reviewer 1"  w:author="Reviewer 1"  w:author="Bob Jones"
word/comments.xml    w:author="Reviewer 1"  w:initials="AS"
word/people.xml      w15:author="Alice Smith"
docProps/core.xml    <dc:creator>Alice Smith  <cp:lastModifiedBy>Alice Smith
```

The `w:author` values in the body and the comment changed. The initials, the `people.xml` entry, and the document properties did not, and the tool reported success regardless. Edit those parts by another route before sharing a document that must not name its reviewer.

## Options

| Option | Effect |
|---|---|
| `--rules <text or file>` | Rules as `source=target` or `source->target`, one per line; a path to a rules file also works. Blank lines and `#` comments are ignored |
| `--output <folder>` | Write rewritten files to this folder, keeping the structure; the originals are untouched |
| (no `--output`) | Rewrite in place, and keep a `.bak` copy of each original; the first backup is never overwritten |
| `--dry-run` | Report without writing documents or backups; the audit log is still written |
| `--log-file <path>` | Put the audit log somewhere other than the job folder |

Exit codes: 0 on success, 1 when a mapped name is still present in a `w:author` after rewriting, and 2 when the rules are invalid, for example `A=B` followed by `B=C`, which the tool rejects with `Cascaded mappings are not allowed`. The desktop window, `docx-reviewer-remap-gui`, offers the same operations with a table of the names found.
