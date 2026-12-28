# Changelog

Starting with v2.0.0, all core logic lives in [bump-core](https://github.com/MilosRandelovic/bump-core). See the [bump-core changelog](https://github.com/MilosRandelovic/bump-core/blob/main/CHANGELOG.md) for details on version checking, parsing, and update logic changes.

This file tracks CLI-specific changes (flags, output formatting, terminal UI), grouped by the day each pull request was opened, in New Zealand time, newest first; 2.2.1 and earlier are grouped by version, and 2.2.2 has no entry. The GitHub release of each version after 2.2.2 lists the entries it shipped, or its commits when it shipped none.

## [2.2.1]

- Resolve MCP dependencies when building `bump-mcp` after `go mod tidy`

## [2.2.0]

- Install the bump MCP server alongside the CLI for scoped absolute, semver-compatible, and minimum-age dependency checks and updates
- Show MCP client registration commands after Homebrew installation

## [2.1.0]

- Add `--minimum-age` / `-a` to exclude releases published within the last 24 hours
- Display non-verbose dependency-check progress separately for each file

## [2.0.0]

- Consume bump-core through its versioned `/v2` Go module path
- Extracted all core logic into [bump-core](https://github.com/MilosRandelovic/bump-core)
- homebrew-bump is now a thin CLI wrapper that imports bump-core as a Go module
- Version is sourced from bump-core (`shared.Version`)
- Validate CLI behavior and Homebrew formula updates in CI

## [1.3.0]

- Add monorepo support to npm parsing

## [1.2.0]

- Ability to merge shorthand flags when calling bump, changed long flags to double-dash

## [1.1.1]

- Fixed peer dependency handling

## [1.1.0]

- Use cache when running multiple bump commands in quick succession
- Improved semver version handling
- Fixed handling of pre-release versions
- Console formatting improvements

## [1.0.1]

- Fixed a number of semver version resolution issues
- Fixed not taking npm deprecated versions into account

## [1.0.0]

- Initial release
