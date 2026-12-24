# Changelog

Notable changes to `orbit-scheduler` are recorded here.

## Unreleased

- Document local workspace installation because `orbit-scheduler` is not available on public PyPI.
- Initial release notes for bounded in-process fixed-delay scheduling, non-overlapping callbacks,
  safe failure metadata, and grace-bounded asynchronous shutdown.
- Schedules and run state remain process-local. Persistence, cron/time-zone rules, distributed
  coordination, retries, and durable or exactly-once delivery are outside this package's scope.
