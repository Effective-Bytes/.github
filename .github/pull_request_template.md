## Summary
<!-- Describe what this PR does and why. -->

## Related issue / ticket
<!-- Link to the issue or task this PR addresses. -->

---

## Tests & Code Review

### Mandatory tasks
- [ ] I have reviewed all code changes in this PR (diff checked).
- [ ] I have verified the feature locally and it meets the acceptance criteria.
- [ ] Patches included in this PR have been reviewed and meet the same criteria.
- [ ] CI checks (tests, linting, coding standards) have passed successfully.

### Functional
- [ ] The feature works as specified (locally or on the test environment).
- [ ] The feature works on all supported browsers and devices (mobile and desktop).

### Non-functional
- [ ] No console errors or warnings.
- [ ] Code follows project coding standards and naming conventions.
- [ ] No sensitive data (tokens, passwords, debug info) is exposed.
- [ ] The code is readable, maintainable, and documented where necessary.

### Specific checks

#### CSS / SCSS
- [ ] `!important` was not used unnecessarily.
- [ ] CSS selectors are scoped to avoid global leaks.

#### PHP
- [ ] Defensive programming principles are applied.
- [ ] No unused or undefined variables.
- [ ] Follows project coding standards.
