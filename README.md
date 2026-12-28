# Ciphero malicious package reports

Reports of malicious packages and agent skills, confirmed by Ciphero.

| Covered | Folder |
|---|---|
| PyPI packages | `osv/pypi/` |
| npm packages | `osv/npm/` |
| RubyGems gems | `osv/rubygems/` |
| Go modules | `osv/go/` |
| Agent skills | `skills/` |

## Package reports

Package reports are in the [OSV format](https://ossf.github.io/osv-schema/).

- One file per package: `osv/<registry>/<package name>.json`. A Go module's report is under its module path, for
  example `osv/go/github.com/<owner>/<module>.json`.
- Each report names the affected versions, says what the package does, and lists indicators under
  `database_specific.iocs`.
- A report is added only after it has been reviewed and confirmed. It is updated when further versions of the same
  package are confirmed.
- `osv/` holds reports and nothing else, so that tools which import OSV files can read it whole. A registry's folder
  is there from its first report.

## Agent skill reports

Reports of malicious skills for AI coding agents are published under `skills/`, one file per skill.

Contact: saoud@ciphero.ai, https://ciphero.ai
