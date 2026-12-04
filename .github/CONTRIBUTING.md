# Contributing to the Project

When seeking to contribute to this project, please follow these steps:

1. **Open an issue first.** Whether you found a bug or have an improvement in mind, [open an issue](https://github.com/novateams/nova.core/issues) and wait for a maintainer to review it. If you already have a fix and are willing to submit a pull request, mention that in the issue.

2. **Create a pull request only after a maintainer confirms it.** The fix or feature might already be in the works without you knowing about it, so waiting for confirmation avoids duplicate effort. Fork the project, make your changes and open a pull request that references the issue. We might ask you to make some changes before accepting it. This is not a reflection on you as a developer, but rather on the direction of the project.

3. **Lint your code.** Before committing, make sure your code is linted with the recommended tools:
   - [ansible-lint](https://ansible.readthedocs.io/projects/lint/) for Ansible code.
   - [Prettier](https://prettier.io/) for formatting YAML, JSON, Markdown and other supported files.

4. **Write good commit messages.** Commit in small, logical chunks and keep the commit messages (titles) clear and concise, since they are used to automatically generate the changelog when releasing new versions of the project.

   Commit messages (titles) must contain the following components:
   - What was changed
   - Where it was changed
   - Why it was changed (when applicable)

   Examples:
   - Set `keycloak` version to 26.8.2
   - Added a feature to set Proxmox VM CPU type in `machine_operations` role
   - Fixed an issue in `join_domain` role, where domain join verification was incorrect when DC was not accessible

By contributing to this project, you confirm that your contributions are your original work or that you are authorized by your employer to submit them, and you agree that they are licensed under the project's [license](../LICENSE).

Thank you for your contributions to the project!
