# KW Diff Snapshot

## Purpose

Compare two snapshot files created by KW Folder Snapshot and report differences. Identifies files that were added, removed, or modified (based on size or timestamp changes). Generates a clear markdown report suitable for auditing changes between snapshots.

## Requirements

- Python 3.10+
- Windows or Linux
- No external dependencies

## Quick Start

```bash
python kw_diff_snapshot.py old_snapshot.md new_snapshot.md
```

## Usage

```bash
python kw_diff_snapshot.py <snapshot_old> <snapshot_new> [options]
```

### Options

- `snapshot_old` - Path to the old (baseline) snapshot file (required, positional)
- `snapshot_new` - Path to the new (comparison) snapshot file (required, positional)
- `--output FILE` - Write the report to a markdown file instead of printing to stdout
- `--version` - Show tool version and exit

## Output

The tool generates a markdown-formatted report with the following structure:

- **Summary section**: Counts of added, removed, and modified files
- **Added section**: List of files present in the new snapshot but not in the old
- **Removed section**: List of files present in the old snapshot but not in the new
- **Modified section**: List of files present in both snapshots with different size or timestamp

If no differences are detected, the report displays "No differences detected."

By default, the report is printed to the console. With `--output`, it is written to a file.

## Safety Notes

- The tool is **read-only**: It never modifies the snapshot files being compared
- Files are compared by exact path (case-sensitive)
- A file is considered **modified** if either its size or last modified timestamp differs
- Empty snapshots can be compared without errors
- The tool does not detect file renames (shown as removed + added)
- The tool does not compare file contents (only metadata from the snapshot)

## Examples

### Compare two snapshots and display the report

```bash
python kw_diff_snapshot.py C:\Snapshots\snapshot_2025-12-20.md C:\Snapshots\snapshot_2025-12-23.md
```

### Save the comparison report to a file

```bash
python kw_diff_snapshot.py snapshot_before.md snapshot_after.md --output changes.md
```

### Compare snapshots from different directories

```bash
python kw_diff_snapshot.py C:\Backup\old\snapshot.md C:\Backup\new\snapshot.md --output C:\Reports\diff.md
```

### Track changes after a build process

```bash
python kw_diff_snapshot.py before_build.md after_build.md --output build_changes.md
```

### Audit deployment changes

```bash
python kw_diff_snapshot.py prod_before_deploy.md prod_after_deploy.md
```

### Compare baseline with current state

```bash
python kw_diff_snapshot.py baseline_snapshot.md current_snapshot.md --output audit_report.md
```
