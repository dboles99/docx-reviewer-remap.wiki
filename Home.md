# docx-reviewer-remap

> The tool rewrites one attribute, and the first duty of its documentation is to name it.

docx-reviewer-remap is a command-line and desktop tool that rewrites the reviewer names stored on Word tracked changes, so that the names shown beside each edit can be replaced with neutral labels such as "Reviewer 1".

**简体中文：** docx-reviewer-remap 按规则把 Word 修订记录中的审阅者姓名（`w:author` 属性）改成别的名称；它只改这一个属性，不改正文，也不处理文档属性、`w:initials` 或 `w15:author`。

**繁體中文：** docx-reviewer-remap 依規則把 Word 修訂記錄中的審閱者姓名（`w:author` 屬性）改成別的名稱；它只改這一個屬性，不改內文，也不處理文件屬性、`w:initials` 或 `w15:author`。

> **Scope, stated first.** The tool rewrites the `w:author` attribute and nothing else. It leaves `docProps/core.xml` (the document's creator and last-modified-by names), `w:initials`, and the `w15:author` attribute in `word/people.xml` exactly as they were. A document that has been through this tool can therefore still name the person it was meant to hide, and a successful run, with exit code 0, does not say otherwise. Anonymity needs those three places handled separately.

## At a glance

| | |
|---|---|
| What it is | A rule-driven rewriter for `w:author` values in every XML part of a DOCX, with backups, a dry run, and a JSON audit log |
| Language | Python 3.10 or later, standard library only (run here on 3.12.10); a Tkinter window and a command-line entry point share one core |
| Tests | 18 tests, all passing, built on small DOCX archives written in code |
| Status | Version 0.1.0. Scope limited to `w:author`; tested on synthetic archives and not on files saved by Word |
| Licence | Apache-2.0 |

## Why it matters

Word stamps every tracked change and comment with the name of its author, and a document passed to a third party carries those names with it. This tool lets an owner replace chosen names with labels across the body, the comments, and any other part that stores a `w:author` value, records each replacement in an audit log, and leaves the surrounding XML untouched, a property that a test pins for the main document part. The narrowness of that promise is deliberate; however, a reader who assumes more would share a document that still names its reviewer, and for that reason this wiki states the exclusions before anything else.

## Skills shown

- File-format knowledge: where a DOCX package stores names (`word/document.xml`, `word/comments.xml`, `word/people.xml`, `docProps/core.xml`), and which of them this tool touches.
- Minimal-change engineering: a text substitution on the zip archive that avoids re-serializing the XML, so that every other byte survives, with a test that proves it.
- Input validation: empty names, duplicate sources, and chained rules (a target that is also a source) are rejected before any file is read.
- Safe output: an output folder, or in-place rewriting with a first-backup-is-kept rule, a dry run, and an audit log.
- Fixing a real defect with a test: targets containing a backslash, a leading digit, or an ampersand are written literally and XML-escaped, as the changelog records.
- Zero dependencies, and a core that a command line and a Tkinter window share.

## Results

All 18 tests pass. For this wiki, the tool was run on a small DOCX written for the purpose, with tracked changes and a comment by "Alice Smith" and one tracked change by "Bob Jones", plus a `people.xml` and a `core.xml` that name Alice. The rule was `Alice Smith=Reviewer 1`.

| Location | Before | After |
|---|---|---|
| `w:author` on two tracked changes in `word/document.xml` | Alice Smith | Reviewer 1 |
| `w:author` on one comment in `word/comments.xml` | Alice Smith | Reviewer 1 |
| `w:author` on Bob's tracked change | Bob Jones | Bob Jones (no rule named him) |
| `w:initials` on the comment | AS | AS |
| `w15:author` in `word/people.xml` | Alice Smith | Alice Smith |
| `dc:creator` and `cp:lastModifiedBy` in `docProps/core.xml` | Alice Smith | Alice Smith |

The command printed `Remapping completed with no lingering reviewer identities.` and exited with code 0, while three of the rows above still held Alice's name or initials. The message refers to `w:author` only. [Evidence](Evidence) has the commands that reproduce the table.

## Pages

- [Getting Started](Getting-Started): install, run the tests, rewrite a sample document.
- [Evidence](Evidence): the tests, the run above, and the known failures.
