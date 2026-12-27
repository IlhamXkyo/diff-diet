# diff-diet

Token-budgeted Git diff compressor and noise filter for LLM code reviews and AI coding agents.

Zero third-party dependencies. Pure Python 3.8+ standard library.

## Install & Run

This package is not published on PyPI. Install directly from GitHub or a local clone:

```bash
pip install git+https://github.com/IlhamXkyo/diff-diet.git
```

Or run locally without installing:

```bash
git clone https://github.com/IlhamXkyo/diff-diet.git
cd diff-diet
python -m diff_diet.cli --help
```

## Quickstart

```bash
# Review unstaged working tree changes as a Markdown prompt
diff-diet

# Cap staged changes to a 3000-token budget and copy to clipboard
diff-diet --staged --budget 3000 --copy

# Pipe any git diff and output a cleaned unified diff with zero surrounding context
git diff HEAD~1 | diff-diet --context 0 --format diff

# Output structured JSON for CI automation
diff-diet main...feature -f json -o review-payload.json
```

## Options

| Flag | Description |
| :--- | :--- |
| `-s, --staged` | Diff staged/cached changes |
| `-b, --budget <tokens>` | Target token budget limit |
| `-f, --format {prompt,diff,json}` | Output format (default: `prompt`) |
| `-c, --context <lines>` | Maximum surrounding context lines per hunk (default: `2`, supports `0`) |
| `-w, --ignore-whitespace` | Skip whitespace-only hunks |
| `--include-noise` | Keep lockfiles, sourcemaps, and generated assets |
| `-g, --goal <text>` | Custom review instruction appended to prompt output |
| `-o, --output <file>` | Write output to file instead of stdout |
| `--copy` | Copy output to system clipboard |
| `--stats` | Print compression summary to stderr |
| `-v, --version` | Print version |
| `-h, --help` | Print help |

## Architecture

1. `diff_diet/classifier.py`: file categorization and priority weights.
2. `diff_diet/parser.py`: unified diff parser.
3. `diff_diet/compressor.py`: context trimming, noise suppression, whitespace filtering, and budget allocation.
4. `diff_diet/formatter.py`: Markdown prompt, unified diff, and JSON serializers.
5. `diff_diet/git_util.py`: `git diff` runner and stdin handling.

## Tests

```bash
python -m unittest discover -s tests -v
```

## Limitations

- Token counts use a character-ratio heuristic (`len(text) / 3.6`), not exact tokenizer counts.
- On Windows, `--copy` pipes UTF-8 to `clip.exe`, which may mis-encode non-ASCII characters depending on the active console codepage.
- Passing arbitrary flags as positional `git_args` forwards them directly to `git diff`.

## License

MIT. See [LICENSE](LICENSE).
