# Workarounds & Techniques

- **Empty fields** → Inspect `_raw` JSON directly.
- **Regex extraction** → Use `rex` to pull values like `"Path":"\Deleted Items"`.
- **Timestamp quirks** → Filter by `Operation` first, then narrow by time.
- **Operation mapping** → Match the investigation question to the right audit operation.

