## Workflow Overview

All work follows this pipeline:

1. Create an **Issue** (task)
2. Create a **feature branch** linked to the issue  
3. Implement the task with incremental commits  
4. Push changes and open a **Pull Request (PR)**  
5. Link the PR to the issue (`Closes #X`)  
6. After review and merge → task is marked **Done**

## GitHub Project (Backlog)

The GitHub Project board is the **single source of truth** for task tracking.

### Structure

- **To Do** → tasks not started  
- **In Progress** → tasks currently being worked on  
- **Review** → awaiting PR approval  
- **Done** → completed and merged  

## Creating and Managing Tasks

All work must begin with an issue.

Each issue should include:

- Clear title  
- Description of the task  
- Expected outcome  
- Assigned team member  

Tasks should be small, focused, and independently completable.


### Task ↔ Code Integration

Each task is directly linked to code changes:

- Branch name should reflect the task  
- Pull Requests must reference the issue:

```
Closes #issue-number
```

This automatically closes the task when merged.

## Updating Task Status

Team members are responsible for keeping tasks updated:

- Move to **In Progress** when work starts  
- Move to **Review** when PR is opened  
- Move to **Done** after merge  

## Sprint Structure

Each sprint includes:

- Selecting a set of issues from **To Do**  
- Assigning tasks to team members  
- Moving tasks across the board as work progresses  
- Reviewing completed work at the end of the cycle  

## Best Practices

- Always create an issue before starting work  
- Keep commits small and descriptive  
- Push frequently  
- Update task status regularly  
- Do not work on unassigned tasks  
- Ensure every PR is linked to an issue  
