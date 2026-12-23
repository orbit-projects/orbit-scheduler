# Orbit Scheduler: development

The scheduler is a small in-process async component. Keep its task count and shutdown wait
bounded, and ensure errors and cancellation cannot silently break lifecycle ownership.

## Local setup and checks

From the repository root:

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

Tests use local coroutines and do not require a broker, database, or external scheduler. They cover
registration bounds, fixed-delay non-overlap, global concurrency, safe failure records, and
bounded/cancelled shutdown. They cannot validate arbitrary application callback cleanup or
multi-process coordination.

## Implementation guidance

- Validate names, intervals, capacities, callbacks, and lifecycle state before starting tasks.
- Preserve one task per bounded registration and do not add a catch-up queue implicitly.
- Keep callback failure metadata free of exception messages, traceback, callback repr, and other
  potentially sensitive values. Sanitize any labels sent to logs or monitoring.
- Keep the first shutdown caller's grace period semantics explicit if shutdown remains shared.
- Observe tasks that outlive close because they suppressed cancellation; do not leak unhandled task
  exceptions.
- Test races among startup, close, callback failure, semaphore admission, and cancellation using
  events instead of fragile timing assumptions.

Follow the repository contribution guide, governance, code of conduct, and security policy. Update
API docstrings and operations guidance whenever lifecycle or timing behavior changes. Report local
checks separately from hosted CI and application deployment validation.

## Release readiness

Before publishing, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the scheduler API, license, typing marker, and
dependency metadata; keep the package provider neutral and lightweight. Verify clean installation
on CPython 3.11–3.14 and compare hosted CI with the declared support range.

Review timing and lifecycle changes against the README. Confirm jobs are registered before startup,
each callback runs alone, and the full interval begins after callback completion. Preserve bounded
registration and global callback concurrency, without adding an implicit catch-up queue. Verify
shutdown stops future runs, honors the documented grace-period semantics, cancels remaining tasks,
and observes tasks whose callback suppresses cancellation. Check startup/close and callback failure
races, and keep failure records limited to safe metadata without exception messages or tracebacks.

Keep process-local limits explicit: schedules and state disappear at restart, and multiple
application workers each run their own copy. Do not imply cron/time-zone support, persistence,
leader election, distributed locking, retry, durable delivery, or exactly-once execution. If a
feature changes those boundaries, coordinate it with a separately designed durable backend rather
than describing the in-process scheduler as a distributed service.

Separate local coroutine tests and hosted CI from deployment evidence. App-level validation should
record process count, scheduler startup/close integration, configured grace period, callback
cancellation behavior, and monitoring/log redaction. No external scheduler or distributed
coordination behavior can be established by this package's unit tests; state those limits in release
notes.
