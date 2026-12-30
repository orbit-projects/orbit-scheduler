# Changelog

Notable changes to `orbit-scheduler` are recorded here.

## Unreleased

- Clarify the package installation prerequisite and remove the source-file inventory from the
  architecture guide.
- Initial release notes for bounded in-process fixed-delay scheduling, non-overlapping callbacks,
  safe failure metadata, and grace-bounded asynchronous shutdown.
- Schedules and run state remain process-local. Persistence, cron/time-zone rules, distributed
  coordination, retries, and durable or exactly-once delivery are outside this package's scope.
