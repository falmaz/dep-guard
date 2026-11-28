## Summary
<!-- Briefly describe what this PR changes and why. -->

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] Policy / allowlist / denylist update
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Documentation / adapter update

## Related Issues
<!-- Fixes # -->

## Verification Checklist
- [ ] `bin/dep-guard` remains Python 3 stdlib-only (no third-party Python dependencies)
- [ ] Added or updated unit tests in `tests/test_dep_guard.py`
- [ ] `python3 -m unittest -v tests/test_dep_guard.py` passes locally
- [ ] `./bin/dep-guard .` passes with `0 BLOCK`
