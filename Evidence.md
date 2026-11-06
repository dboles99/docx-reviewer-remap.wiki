# Evidence

The evidence for this tool has two halves, and the second matters more to a user: tests that prove the `w:author` rewrite is exact, and a demonstration that nothing else is rewritten. A reader deciding whether to trust the tool with a document should read both, because the first half shows that the tool does what it says and the second shows how much that is.

> **Scope.** Only `w:author` is rewritten. `docProps/core.xml`, `w:initials`, and `w15:author` in `word/people.xml` are untouched, and the success message and exit code 0 refer to `w:author` alone.

## Tests

The suite holds 18 tests in one file, `tests/test_remap.py`, and all 18 passed on the run recorded for this wiki (Python 3.12.10 on Windows, 0.56 seconds). Each test builds its own small DOCX-shaped archive in code, so none depends on a real document. A GitHub Actions workflow in the repository runs the same suite on Ubuntu with Python 3.12 for every push and pull request; its results were not inspected for this wiki.

| Area | Tests | What it checks |
|---|---|---|
| Rule parsing | 7 | Both separators (`=` and `->`) and `#` comments parse; rules load from a file; five bad inputs raise (no separator, empty source, empty target, a duplicate source, a chained rule) |
| Scanning | 2 | Author counts aggregate across nested folders and ignore non-DOCX files; a single file is accepted |
| Remapping | 5 | The output folder mode leaves the source untouched and leaves unmapped reviewers alone; only the author attribute changes in `word/document.xml` and the archive's entry list is identical; in-place mode keeps the first `.bak`; a dry run writes nothing; a target with a backslash, a digit, and an ampersand is written literally and XML-escaped |
| Scope | 1 | A name in `docProps/core.xml` is not rewritten (the test is named for this limit) |
| Core functions | 1 | Extracting and applying metadata round-trips in memory |
| Command line | 2 | An end-to-end run writes a timestamped audit log; cascaded rules exit with code 2 |

Two of these tests carry the weight of the design. The test that compares `word/document.xml` before and after asserts that the result equals the original with only the author attribute replaced, which is the property that a text substitution on the archive, in place of an XML round trip, is meant to give. The scope test documents the principal limit in executable form, so that the limit cannot be forgotten without a test changing.

## What the tool does not change

For this wiki the tool was run on a sample built to name one person in every place a name can live. The script is on [Getting Started](Getting-Started), and the result is summarized here:

| Part | Attribute | Before | After |
|---|---|---|---|
| `word/document.xml` | `w:author` (two tracked changes) | Alice Smith | Reviewer 1 |
| `word/comments.xml` | `w:author` | Alice Smith | Reviewer 1 |
| `word/document.xml` | `w:author` (unmapped reviewer) | Bob Jones | Bob Jones |
| `word/comments.xml` | `w:initials` | AS | AS |
| `word/people.xml` | `w15:author` | Alice Smith | Alice Smith |
| `docProps/core.xml` | `dc:creator`, `cp:lastModifiedBy` | Alice Smith | Alice Smith |

The audit summary read `{"total_files": 1, "replacements": {"Alice Smith": 3}, "lingering": {}}`, the log message read "no lingering reviewer identities", and the exit code was 0. The word "lingering" counts only mapped names still present in a `w:author` attribute, so the report is correct about what it measures and silent about the three places above. The pattern that finds names, `w:author="..."`, does not match `w15:author="..."`, because the characters before the colon differ.

## Check it yourself in 5 minutes

```bash
git clone https://github.com/dboles99/docx-reviewer-remap.git
cd docx-reviewer-remap
python -m venv .venv
.venv/bin/pip install -e ".[dev]"      # Windows: .venv\Scripts\pip install -e ".[dev]"
.venv/bin/python -m pytest -q
```

Then save the two scripts from [Getting Started](Getting-Started) as `make_sample.py` and `show_names.py` in an empty folder, and run:

```bash
python make_sample.py
docx-reviewer-remap in --rules "Alice Smith=Reviewer 1" --output out    # use the full path of the entry point if needed
python show_names.py in/sample.docx out/sample.docx
```

Expected results: `18 passed`; `wrote in/sample.docx`; the two log lines with exit code 0; and the before-and-after listing in which the body and comment names change to "Reviewer 1" while `w:initials`, `people.xml`, and `core.xml` keep Alice. To see the protections, run the command with `--dry-run` (nothing is written, and the log is), with `--rules $'A=B\nB=C'` (exit code 2 and a message naming the cascade), and without `--output` (the original becomes `sample.docx.bak`).

## Known failures and gaps

- **Three places keep the name.** `docProps/core.xml`, `w:initials`, and `w15:author` in `word/people.xml` are not touched, and a test pins the first of them. The tool does not warn when it leaves them.
- **A part that is not UTF-8 is rewritten even when no rule matches it.** Every `.xml` part is decoded as UTF-8 with undecodable bytes ignored and then encoded again. In a test archive with a UTF-16 part holding no author attribute, the part came out at 126 bytes from 130 in the output file, so the claim that everything else is byte for byte what it was holds for UTF-8 parts and not for others. Standard Word parts are UTF-8, which makes the case unusual, and it was not tried on a file saved by Word.
- **Rules match the escaped text.** A name containing `&` appears as `&amp;` in the XML, and the rule source must be written that way.
- **`--dry-run` still writes the audit log**, and the log holds file paths and the reviewer names found and replaced. The security notes advise keeping it out of version control.
- **Only `.docx` files** are processed: no `.doc`, no special handling for macro-enabled files, and no encrypted documents.
- **The tests use minimal archives, not files saved by Word.** The tool should be tried on a copy of a real document first.
- **The desktop window was not opened for this wiki.** It shares its core with the command line, a scan table lets the user edit the new names, and no automated test covers it.
