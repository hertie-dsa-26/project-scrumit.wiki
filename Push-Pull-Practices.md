## Branching Strategy

We use a feature-based workflow:

* `main` branch → stable, shared codebase  
* `feature` branch → individual tasks  

All work is done on feature branches created from `main`. 
As we assign coding tasks, each team/person is in charge of creating their own branch to work on. After creating the branch they will have to clone it on your laptop and work directly on there with your team.

Naming the branch: 
* For features: `feature/name`
* For other tasks: `taskname`

---

## Workflow

Create a feature branch from `main`
1. Implement changes with small, clear commits
2. Push and Pull regularly to GitHub
3. Open a Pull Request to `main`
   1. This should be done every time a major step in the feature is achieved, not just at the end
   2. Squash commits before pushing to `main`
4. Review
   1. Each team is in charge of reviewing their own pull requests
5. Merge only after ensuring there won’t be issues

### Commits

* You should commit every time you save your progress, don’t be shy!
* Keep commits small and focused  
* Use clear, descriptive messages  

### Push & Pull

* Push frequently (not only at the end)  
* Pull before starting work:

  ```bash
  git pull origin main
  ```
* This reduces merge conflicts and keeps work aligned.

### Pull Requests

Each pull request should include:
* Clear description of changes  
* Reference to related issue in the project backlog (e.g. `Closes #12`)  

Commits may be **squashed** before merging to keep history clean.
* What it does: instead of pushing all the commits it took to complete a feature it melts them into one with a description of each step you took to reach that intermediary step (copilot already creates the description for you)
* Why: to avoid making the history of our `main` branch crowded and messy. 

---

## Conflict Resolution Policy

In case of merge conflicts:

1. Pull the latest `main` branch
2. Resolve conflicts locally
3. Ensure the code runs correctly
4. Recommit and push changes

Conflicts should be resolved by the author of the branch.  
If unclear, consult the relevant contributor before resolving.

## Branch Protection Rules

To maintain code quality:
* Direct pushes to `main` are not allowed  
* All changes must go through Pull Requests  
* At least one approval is required before merging  