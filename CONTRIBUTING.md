## Contributing to LBRY

https://lbry.tech/contribute

## Code formatting

This project uses [yapf](https://github.com/google/yapf) with the
configuration in `.style.yapf`. The configuration follows PEP 8 with a
120 column limit (the same limit pylint enforces in `setup.cfg`), so it
stays as close to the existing code as reasonably possible.

Install the formatter and enable it as a commit hook:

```
pip install -e .[lint] pre-commit
pre-commit install
```

The pre-commit hook formats the files in each commit, so existing code
converges on the new style gradually and no wholesale reformat is
needed. To format files manually use `make format`, and `make
format-check` to only show what would change. Generated protobuf
modules (`*_pb2.py`) and the wordlist data in `lbry/wallet/words/` are
excluded from formatting.

In PyCharm, run `make idea` and enable the File Watchers plugin.
`scripts/idea/watcherTasks.xml` is copied to `.idea/` and runs
`yapf -i` on each saved Python file. If yapf is not on the PATH, point
the watcher's program setting at the yapf executable in your virtual
environment.
