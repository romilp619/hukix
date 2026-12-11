# Contributing to Hukix

## Set up your checkout

Use Python 3.10 or later. Fork the repository, clone your fork, and
install from the checkout. A virtual environment is recommended.

```bash
git clone https://github.com/YOUR-USERNAME/hukix.git
cd hukix
python3 -m pip install .
python3 -m unittest tests.selftest
```

The selftest uses a scripted provider. You don't need network access,
an API key, or third-party runtime packages to run it.

## Pick an issue

Look for an open issue that one person can finish in one sitting.
Check for an assignee, an existing claim in the comments, or a linked
pull request. If it's available, comment that you'd like to take it
before you start. If the change is larger, agree on a smaller first
step with the maintainers.

## Make and test your change

- `nexvora.py` contains the Python CLI and agent.
- `tests/selftest.py` contains the Python selftest suite.
- `vscode-extension/` contains the VS Code extension.

Keep the Python runtime standard-library-only. Add tests for new or
changed behavior and run the selftest before opening a pull request.
If you change flags, commands, providers, or configuration, update the
affected README and docs examples in the same change. The selftests
check that the CLI reference and provider docs agree with the code.

In your pull request, summarize what changed and why, link the issue,
and list the tests you ran. Note anything you couldn't verify.
