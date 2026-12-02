# Continuous integration

Pull-request updates cancel obsolete validation runs. Runs on integration branches
and release operations finish normally. Existing test commands and required check
names are preserved. Public repository jobs use standard GitHub-hosted runners;
private jobs keep their organization runner configuration.

PRs retain race tests and build Linux amd64/arm64. The complete cross-platform
release matrix still runs for pushes, releases and explicit rebuilds.
