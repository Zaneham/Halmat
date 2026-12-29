# Changelog

## Unreleased

### Fixed

- VAC pointers are resolved relative to the current 1800 word block, so
  programs longer than one block read the right values. (#27)
- DO WHILE, DO UNTIL and DO FOR follow the flow numbers PASS2 uses, so
  EXIT, REPEAT, UNTIL on a FOR, variable and negative steps, and a
  RETURN from inside a loop all work. (#27)
- A zero step in a DO FOR behaves like a positive step, as the compiled
  code does. (#27)

### Added

- test_big and test_loops in `make test-all`. (#27)
