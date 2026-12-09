# akvo/.github

Default community files for Akvo repos. GitHub shows these in any akvo repo that has no copy of its own:

- [`.github/pull_request_template.md`](.github/pull_request_template.md): the PR template.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): how to contribute.
- [`docs/standards.md`](docs/standards.md): the Akvo code standards.

This repo must stay **public**: a private `.github` repo gives no defaults to public repos. It enforces nothing; checks run from [`akvo/composite-actions`](https://github.com/akvo/composite-actions).

The PR template is a copy. Its source is `components/quality/common/.github/pull_request_template.md` in [`akvo/akvo-app-deploy`](https://github.com/akvo/akvo-app-deploy): change it there first, then copy it here unchanged.
