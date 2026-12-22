# Changelog

---
## v2.3.0 (2026-12-22)
### Improvements
- `sentry-sdk` is now supported in versions 2 and 3 (was 2 only).
- `structlog` is now supported in versions 24 to 26 (was 24 only).

## v2.2.0 (2026-10-19)
### Bug fixes
- Safe Init no longer re-initializes Sentry when reporting an error if the application has already initialized it. Re-initializing replaced the application's Sentry client, discarding its options: `before_send` hooks (e.g. ones scrubbing sensitive data) were skipped, and settings such as the release and sample rates were lost for the rest of the execution.

### Improvements
- Replaced the `sentry_sdk.Hub` and `sentry_sdk.push_scope` APIs, deprecated in `sentry-sdk` 2.x, with `sentry_sdk.get_client` and `sentry_sdk.new_scope`.
- `redis` is now supported in versions 5 to 8 (was 4 to 5). The secret cache client no longer retries and speaks RESP2, so redis-py 8's defaults (10 retries, RESP3) can't stall initialization on every secret lookup when Redis is unreachable.

## v2.1.0 (2026-10-05)
### New features
- Safe Init now resolves secrets again in the first invocation after a SnapStart restore. Before, every restored execution environment used the secrets resolved when Lambda published the version. Functions that do not use SnapStart are not affected.

## v1.4.1 (2026-08-04)
### Bug fixes
- Safe Init now fetches secrets from AWS Secrets Manager in batches of 20, the most the `BatchGetSecretValue` API accepts in a single call. Resolving more than 20 uncached secrets used to fail all of them. A batch that fails no longer discards the secrets resolved by the other ones.

### Improvements
- Secret resolution failures are now logged without their traceback. The renderer used in the runtime environment serializes the local variables of every frame, which would expose the values of the secrets resolved so far.
- `boto3` is now required in a version that provides the `BatchGetSecretValue` API.

## v1.4.0 (2025-04-02)
### New features
- Safe Init now automatically checks if your Lambda function's return value can be serialized to JSON. If not, it will report the issue to Sentry while allowing execution to continue normally. This helps catch issues with returning non-serializable objects like UUID instances early without breaking your Lambda's execution flow.

### Development
- Migrated the project to use uv for dependency management and virtual environments.

## v1.3.0 (2024-09-26)
### New features
- Safe Init now allows you to work around the crazy 4KB limit on environment variables in AWS Lambda. Just put some of your environment variables in a JSON file (`.env.json` by default) and Safe Init will take care of the rest.

## v1.2.3 (2024-09-24)
### Improvements
- Safe Init will now fall back to fetching secrets from AWS Secrets Manager if fetching from Redis throws any exception.

## v1.2.2 (2024-09-09)
### Improvements
- AWS Secrets resolution will use batch method to reduce number of API calls and network round trips.

## v1.2.1 (2024-08-01)
### Improvements
- Safe Init will no longer add the configured AWS Secrets Manager secret ARN prefix to the specified value if it already contains a prefix.

## v1.2.0 (2024-07-29)
### BREAKING CHANGES
- Setting Slack webhook URLs and custom loggers using monkey patching wasn't working reliably and is no longer supported. Instead, use ContextVars to set your desired values and Safe Init will read them automatically.

### Improvements
- Fixed Slack notifications not being sent when Safe Init couldn't gather enough information to identify function execution context.

## v1.1.6 (2024-07-25)
### Improvements
- Added a new option (`SAFE_INIT_ALWAYS_NOTIFY_SLACK`) that enables Safe Init to notify Slack about failures even if a Sentry notification has been sent successfully.

## v1.1.5 (2024-07-24)
### Bug fixes
- Fixed a bug where the value of an AWS Secrets Manager secret wasn't always returned as a string.

## v1.1.4 (2024-07-22)
### New features
- Added a new option that allows specifying a common ARN prefix for all secrets using the `SAFE_INIT_SECRET_ARN_PREFIX` environment variable.

### Bug fixes
- Fixed a bug where a KeyError could be raised if an environment variable was no longer found after function import phase.

## v1.1.3 (2024-06-10)
### Bug fixes
- Fixed a bug where setting environment variables to a false-like value (e.g. `0`, `false`, `off`, `no`) would not work as expected.

## v1.1.2 (2024-05-07)
### Bug fixes
- Fixed a bug where resolved AWS Secrets Manager secrets were being accessible during the initialization, but not during the execution of the Lambda function.

## v1.1.1 (2024-05-07)
No significant changes.

## v1.1.0 (2024-05-07)
### New features
- AWS Secrets integration: Safe Init can now automatically fetch secrets from AWS Secrets Manager and inject them into your Lambda function's environment variables.

## v1.0.2 (2024-04-12)
### Improvements
- Timeout notifications now include additional tags and attachments in Sentry events.
- Added tags to uncaught exception events in Sentry.

### Documentation
- Updated `README.md` with screenshots of Slack notifications.

## v1.0.1 (2024-04-11)
### Improvements
- Added Lambda function name to timeout notification logs and Sentry events.
- Updated package compatibility with `ddtrace` and `datadog-lambda` to all available versions.

### Documentation
- Updated `README.md` and documentation site with quick links to GitHub, PyPI and the documentation site.

## v1.0.0 (2024-03-25)

- **First Public Release**!
