## Overview
These are some general guidelines to consider when publishing code reviews. This guide is not specific to any particular language, framework, or technology and aims to help engineers;

- Produce higher quality code by focusing on a specific problem.
- Review code quickly to unblock follow up work.
- Minimize CR churn due to scope creep.

A code review should focus on solving a very specific problem. Completing a task may require solving a few subproblems on a single or multiple packages, and the SDE must decide how to publish the changes.

Below are recommendations to follow when working on a task.

### CR Recommendations
#### Use [ConventionalCommit](https://www.conventionalcommits.org/) specification for commit messages
The spec follows a well known pattern used across many software teams that supports both humans and automation tools to quickly digest a commit log.

##### Format
```
<type>[optional scope]: <description>

[optional body]

[optional footer]

issue: <link>
cr: https://code.amazon.com/reviews/<cr-id>
```

##### Commit Types
- **feat**: adding or updating a new feature
- **fix**: bug fixes
- **refactor**: code cleanup and abstractions. should avoid adding functionality.
- **docs**: readme updates and comments.
- **tests**: adding new tests or changing existing tests. 
- **chore**: anything else that does not add/remove functionality or significantly work code. (e.g. removing commented code, removing feature flags, other cleanup tasks etc)
- **style**: customizations to UI components (websites only). NOT CODING STYLE changes.

#### Submit smaller CRs focused on solving a single problem.
A smaller CR is;
- Easier to review.
- Require less refactoring from feedback.
- Hides fewer bugs.

#### Submit multiple CRs per issue if solving multiple subproblems.
Some issues can be broken down into subproblem to solve completely. Avoid doing all the work in one CR to prevent large multi-page reviews.
Submitting smaller incremental CRs minimizes time and effort to review each change, and allows for addressing feedback in follow changes to minimize churn.

#### Publish infra code changes in separate CR.
This allow infra changes to be reviewed without bias to only the immediate use context.

#### Minimize overlap between different commit types.
It is unavoidable that multiple commit types will be applicable to a commit. In such case, use the type that reflects the bulk of the change. Generally, minimize the overlap between commit types especially for these three; fix, feat, refactor.

#### Associate all CRs with an issue.
Always link an issue in the CR commit message. The issue directly does not have to mention the reason for the changes but it represents the task under which the CR was completed. For example, as part of a task to add a new feature, you may first need to do some minimal refactoring which should be completed in a separate CR but linked to the same issue. Enforce this using code linter for language.

#### Ensure all TODO in code have an issue link referenced.
For TODOs left in code, create an issue and link it directly in the TODO comment.  Enforce this using code linter for your language.