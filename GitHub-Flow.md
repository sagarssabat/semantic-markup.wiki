# Workflow for developer

1. ## Create a new branch

    Create a new branch from development. The naming convention for branch should be `{Jira-ticket-no.}-{short-description}`. Move issue into ‘In Progress’ on Jira. Your branch name should be descriptive so that others can see what is being worked on.

1. ## Add Commits

    Once your branch has been created, it's time to start making changes. Whenever you add, edit, or delete a file, you're making a commit and adding them to your branch. This process of adding commits keeps track of your progress as you work on a feature branch.
    _Note: Break your development logically and add commits, since Git tracks your changes and then displays them as commits._

1. ## Open a Pull Request

    Once the piece of work/task assigned to you is done, open a pull request. Add respected labels according to the nature of your pull request. Pull Requests provide a way to notify project maintainers about the changes you'd like them to consider.

1. ## Pull Request Summary (PR Template)

    PR template will consist of several points mentioned below:

    - Jira ticket reference
    - Short description
    - Type of PR
    - Performed unit tests for all devices & browsers
    - The environment of PR created

    When you add a pull request template to your repository, project contributors will automatically see the template's contents in the pull request body.

1. ## Discuss and review your code

    Once a Pull Request has been opened, the person or team reviewing your changes may have questions or comments. Perhaps the coding style doesn't match project guidelines, the change is missing unit tests. Pull Requests are designed to encourage and capture this type of conversation.
    _Note: If any of the reviewers ask for the change request, further commits need to be created in the same PR, unless which the branch will not be merged._

1. ## Merge Pull Request

    Once the code review process is done by the reviewers, it's an reviewer's responsibility to ensure that the branch is merged and deleted.

## Adding labels to Pull Request

Labels are used to sort and describe issues and pull requests. Labels help reviewers to identify the nature of the Pull Request that is created. Below are some of the labels mentioned that are used frequently:

1. **Needs Review:** Specifies that the nature of the Pull Request needs to be reviewed.

1. **Don't Merge:** Specifies that Pull Request created is not in a state of merging as there is still sort work is required.

1. **Needs Work:** Specifies that the label is used to provide feedback while reviewing the code.

## Best Practices for Developers

1. ### Don’t git push straight to Master/Staging/Development

    All commits should be pushed to any of the respected branches through pull requests.
    _Note: For Repository Admin, it is always a good idea to turn on git branch protection._

1. ### Don’t commit code as an unrecognized author

    Ensure your Git client is configured with the correct email address and linked to your GitHub user.

1. ### Create a meaningful git ignore file

    A _.gitignore_ file is a must in each repository to ignore predefined files and directories. It will help you to prevent secret keys, dependencies and many other possible discrepancies in your code

1. ### Use a branch naming convention

    Adopting a consistent branch naming convention is essential to keeping your repository organized as your team grows in size. An efficient naming convention will allow you to keep merge conflicts at a minimum while ensuring your developers are as productive as possible.

1. ### Delete stale branches

    Every time one branch is merged into another, the branch that is merged in becomes stale, assuming further work isn’t being done in it.

1. ### Don’t leak secrets into source control

    Secrets, or secret keys or secret credentials, include things like account passwords, API keys, private tokens, and SSH keys. You should not check them into your source code.
