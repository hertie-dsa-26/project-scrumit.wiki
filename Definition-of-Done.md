A Backlog item is considered "DONE" when ALL of the following criteria are met:

### Code Quality
- [ ] Code is written following style guide
- [ ] Code is in a feature branch (not `main`)
- [ ] No commented-out code or debug print statements
- [ ] Variable and function names follow naming conventions
- [ ] Code is properly formatted (use `black` formatter)
- [ ] No linting errors (checked with `flake8` or `pylint`)

### Testing
- [ ] Unit tests written for new functions/classes (where applicable)
- [ ] All existing tests still pass
- [ ] Manual testing completed and documented
- [ ] Edge cases considered and tested
- [ ] Tests are documented with clear descriptions

### Code Review
- [ ] Pull request created with clear description
  - What changed
  - Why it changed
  - How to test it
- [ ] At least 1 team member has reviewed and approved
- [ ] All review comments addressed or discussed
- [ ] No unresolved conversations in PR

### Documentation
- [ ] Docstrings added to all functions and classes
  - Purpose of function
  - Parameters described
  - Return values described
  - Example usage (if complex)
- [ ] README updated if feature affects user experience
- [ ] GitHub issue updated with outcome/notes
- [ ] Any new dependencies added to `requirements.txt`

### Integration
- [ ] Code merged to `main` branch
- [ ] No merge conflicts
- [ ] Application runs successfully after merge
- [ ] No breaking changes to existing features
- [ ] Database migrations run (if applicable)

### Demo-Ready
- [ ] Feature works end-to-end
- [ ] Can be demonstrated to stakeholders
- [ ] User-facing features have been tested in browser/interface (when applicable)
- [ ] Performance is acceptable (no significant slowdowns)
