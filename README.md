# .github

Community health repository for the **ShiftHall** organization.

It provides default community files to every repository in the organization:

- the pull request template;
- the issue forms (spike, bug, task);
- the contribution guidelines;
- the security policy.

## How defaults work

GitHub applies these files to any repository in the organization that does not
have its own version. A repository can override any of them by adding a file
with the same name in its own `.github/` folder.

## Public repository

This repository is **public**, which GitHub requires for the defaults to apply
across the organization. It must never contain:

- secrets, tokens, keys or credentials;
- internal architecture details;
- personal data.

Review every change to this repository with this in mind before merging.