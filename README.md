# simon-claims-index

Verified citations shared by projects: each entry says **cite these sources to support this claim**, with the exact
location and a verbatim quote, so a citation checked once is not looked up again. Maintained with the `research`
skill of [general-kit](https://github.com/ssrothman/simon-claude-marketplace) (`claims.py`).

## Layout
- `<topic>.md`: one file per topic, a `# Title` line, then entries.
- `refs.bib`: the verbatim BibTeX (from INSPIRE for HEP, else the publisher or Crossref) of every cited source, keyed
  by the INSPIRE texkey when there is one.

## Entry
```markdown
## <claim-id>
- claim: <the statement, worded with its conditions>
- sources:
  - <bib key>, <location (section, equation, table, page)>: "<verbatim quote>"
- verified: <YYYY-MM-DD>, <how it was checked (which text, which location)>
- status: verified
- used-in: <project>:<path>, ...
- notes: <optional>
```
`status` is `verified` or `needs-recheck`. An entry is added only after the location was opened and the quote found
verbatim in the full text (`quotecheck.py`).

## Use
```
claims.py search <checkout> <term> [<term> ...]
claims.py add <checkout> --topic <stem> --id <id> --claim '...' --source 'key|location|quote' \
    --verified '<date>, <how>' --bib <entries.bib>
claims.py check <checkout> [--texts <literature>/.cache]
```
A project names its checkout in the *Project roles* table of its `CLAUDE.md`. Run `claims.py check` before
committing.

## License
MIT (see LICENSE). Quotes are short excerpts of the cited works, for citation.
