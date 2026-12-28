# Changelog

All notable changes to this package are recorded here. [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format; [SemVer](https://semver.org/spec/v2.0.0.html) versions.

## [Unreleased]

## [0.3.0] - 2026-12-28 - `VoteAsync` casts the vote

### Fixed

- **`PullRequests.VoteAsync` sent `PATCH`; Azure DevOps casts votes with `PUT`** (#18). On the reviewer URL, `PATCH` is a different operation that edits only `isFlagged` and `hasDeclined`. `VoteAsync` now sends `PUT`, with the same URL and body as before.

  **Who was affected:** every caller of `VoteAsync`, in 0.1.0 to 0.2.0. Whether Azure DevOps refused the old request or accepted it without recording the vote has not been checked against a live organization, so do not assume that an approval cast by an earlier version was recorded.

  **After upgrading:** no code change. Two rules of the `PUT` operation now apply. It adds the identity as a reviewer if it is not one yet. An identity can set only its own vote, so `reviewerId` must be the identity that owns the PAT; for any other identity the vote must be 0.

### Added

- `AdoRestClient.PutJsonRawAsync<T>`, the `PUT` escape hatch next to the `GET`, `POST`, `PATCH` and `DELETE` ones.

### Documentation

- The README named the escape hatches `GetAsync<T>`, `PostJsonAsync<T>` and `PatchJsonAsync<T>`, which are not public. They are `GetRawAsync<T>`, `PostJsonRawAsync<T>` and `PatchJsonRawAsync<T>`.

## [0.2.0] - 2026-11-20 - .NET 11 in, .NET 8 and .NET 9 out

### Changed

- **Multi-targets `net10.0;net11.0`** instead of `net8.0;net9.0;net10.0` ([ADR 0015](https://github.com/tamp-build/tamp/blob/main/docs/adr/0015-target-framework-strategy.md)). .NET 11 shipped 2026-11-10 and .NET 8 and .NET 9 reached end of support the same day; the rule is to add a TFM the day a release ships and drop one the day Microsoft ends its support. `global.json` pins SDK 11.0.100.

  **If you target `net8.0` or `net9.0`, stay on the previous version** — this one carries no assets your project can resolve.

- **`Tamp.*` pinned to 1.21.0**, which carries a SARIF fix worth knowing about if this project's output is read as evidence: before 1.21.0, a SARIF result whose scanner omitted `level` was read as `none` — the least severe value — instead of the declared `warning`, on every runtime before net11 ([tamp#166](https://github.com/tamp-build/tamp/issues/166)).

- **Publishing moved to nuget.org trusted publishing (OIDC).** The `tamp_nuget_api_key` org secret expired 2026-11-01 along with every other pre-2026-08-17 nuget.org key. The publish job now mints a short-lived key from its own OIDC token, so there is no long-lived credential to rotate or leak.

## [0.1.1] — 2026-09-27

### Added

- Package now ships XML documentation files (`.xml`) alongside the assembly, so consumers get IntelliSense and API docs. (Mirrors [tamp-build/tamp#3](https://github.com/tamp-build/tamp/pull/50).)
