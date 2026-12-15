
# Version Control and Development

[Back to README](../README.md)

## Contents

- [Version Control and Commit Conventions](#version-control-and-commit-conventions)
- [Git Commit Evidence](#git-commit-evidence)
  - [Test-Driven Development Commit Evidence](#test-driven-development-commit-evidence)
- [Git Ignore Configuration](#git-ignore-configuration)
- [Changes During Development](#changes-during-development)
- [Version Control Evaluation](#version-control-evaluation)

---

# Version Control and Commit Conventions

I used Git and GitHub throughout the development of UniNotes to manage changes and track my progress.

The GitHub repository is available at:
https://github.com/thanushsutharsan/uni-notes

I also used structured commit message prefixes to identify different types of changes made during development.

For example, I used:

- `docs:` for documentation updates, including changes to the README.

- `chore:` for general project maintenance, organisation and supporting configuration tasks.

This style of commit messaging made it easier to identify the purpose of a change by reading the commit message.

For example, a documentation change would begin with `docs:`, followed by a short description of what was updated.

A general maintenance change would begin with `chore:`.

I found this approach useful because the project involved several different development activities, including adding functionality, updating the README, fixing problems and maintaining the project structure.

Using structured commit messages helped me keep my development history more organised.

I also tried to make commit descriptions meaningful rather than using vague messages that did not explain the changes.

Version control was particularly useful when working on different parts of the project because it allowed me to review previous changes.

GitHub provided a remote repository where the project files and commit history could be maintained.

The `.gitignore` file also helped prevent selected local files from being included in the repository.


## Git Commit Evidence

Throughout the development of UniNotes, I used Git commits to maintain a record of the changes made to the project.

The commit history provides evidence of the development process, including changes to application functionality, documentation, configuration and bug fixes.

To review the development history, I used the following Git command:

```bash
git log --oneline
```

This command displays the shortened commit hash alongside the corresponding commit message.

I also used the following command to display additional information, including the commit date:

```bash
git log --pretty=format:"%h | %ad | %s" --date=short
```

Each commit has a unique identifier, which makes it possible to reference a specific change made during development.

The GitHub commit history is available at:

[UniNotes GitHub Commit History](https://github.com/thanushsutharsan/uni-notes/commits/main/)

### Selected Development Commits

The following table provides examples of significant commits made throughout the development of UniNotes.

| Commit Hash | Date | Commit Message |
|---|---|---|
 aafef4e | 2026-11-04 |  chore: add automated testing folder with screenshots
183cb30 | 2026-11-04 |  fix: ressolve staticfiles manifest errors in automated test in notes/test.py
064aada | 2026-11-04 |  docs: add code quality and organisation section to README.md file
5a61021 | 2026-11-04 |  docs: add defensive programming section to README.md file
1b666aa | 2026-11-04 |  chore: add denfensive testing folder with screenshots
a55d211 | 2026-10-22 |  docs: add security section to README.md file

### Git Commit History Evidence
![commit-log-evidence](../static/images/commit-log-evidence.png)


### Test-Driven Development Commit Evidence

During the development of Stripe Checkout API error handling, I used separate Git commits to demonstrate the sequence of the test-driven development process.

Rather than implementing the correction and automated test within a single commit, I committed the failing test before introducing the exception handling functionality.

This provided evidence that the expected behaviour was defined before the correction was implemented.

#### ▸ RED Stage Commit

The first commit introduced an automated test that simulated a Stripe API connection failure.

The purpose of this commit was to establish the expected behaviour of the application when Stripe Checkout session creation was unsuccessful.

At this stage, the automated test produced an error because the required exception handling functionality had not yet been implemented.

#### ▸ GREEN Stage Commit

The second commit introduced the exception handling functionality within the checkout view.

Following the implementation, the previously unsuccessful automated test passed.

Separating these changes into individual commits provided a clear record of the development process.

#### ▸ TDD Commit History

| Commit Hash | Date | Commit Message | Development Stage |
|---|---|---|---|
fa27c2a | 2026-12-04 |  chore: add tdd testing folder with screenshots
937cce9 | 2026-12-04 | fix: handle Stripe checkout API errors with user feedback | Green
974e5fa | 2026-12-04 | test: add failing test for Stripe checkout API error  handling | Red


![Test-driven development commit history](../static/images/testing/tdd-testing/stripe-tdd-commits.png)

*Figure: Git commit history demonstrating that the automated test was committed before the implementation of the Stripe exception handling functionality.*

#### ▸ Justification for Separate Commits

I used separate commits because combining the test and correction into a single commit would make it more difficult to demonstrate that a test-first development approach had been followed.

The individual commits allowed the development history to show:

- The original missing functionality.
- The introduction of the automated test.
- The implementation of the correction.
- The relationship between the test and the resulting functionality.

I used the `test:` prefix to identify changes relating to automated testing and the `fix:` prefix to identify corrections to existing application functionality.

Following the successful implementation, I reviewed the code and executed the complete automated test suite before pushing the completed changes to GitHub.

This avoided deploying the intentionally incomplete RED stage to the production environment.

The full testing procedure is documented within the [Test-Driven Development](testing.md#test-driven-development-tdd) section.

#### ▸ Version Control Evaluation

Using separate Git commits for the test-driven development process improved the transparency of the development history.

It demonstrated how an identified limitation was converted into a testable requirement before being addressed through changes to the application code.

This approach also made it easier to identify the purpose of each individual change and understand the order in which the changes were implemented.

In future projects, I would apply this approach more consistently when developing new functionality and correcting existing defects.


## Git Ignore Configuration

I used a `.gitignore` file to prevent unnecessary, sensitive and environment-specific files from being included in the GitHub repository.

The `.gitignore` file is located in the root directory of the UniNotes project.

### Git Ignore File

```gitignore
.env
.venv/
venv/
__pycache__/
*.py[cod]
*.sqlite3
db.sqlite3
staticfiles/
.DS_Store
```

### Explanation of Excluded Files

| File or Directory | Purpose |
|---|---|
| `.env` | Prevents local environment variables and potentially sensitive configuration values from being committed. |
| `.venv/` | Excludes the local Python virtual environment. |
| `venv/` | Excludes alternative Python virtual environment directories. |
| `__pycache__/` | Excludes automatically generated Python cache directories. |
| `*.py[cod]` | Excludes compiled Python files. |
| `*.sqlite3` | Excludes local SQLite database files. |
| `db.sqlite3` | Excludes the default local Django database. |
| `staticfiles/` | Excludes generated static files collected during deployment preparation. |
| `.DS_Store` | Excludes automatically generated macOS directory metadata. |

### Benefits of Using Git Ignore

Using a `.gitignore` file helped me maintain a cleaner and more organised repository by excluding files that were not required within version control.

Excluding the `.env` file also helped reduce the risk of accidentally exposing sensitive configuration information.

Excluding virtual environments and generated files reduced unnecessary repository content.

The local development environment could instead be recreated by installing the dependencies listed in the project's requirements file.

However, a `.gitignore` file does not remove sensitive files that have already been committed to Git. Therefore, it is important to review files before committing them.

Overall, the `.gitignore` configuration supported security, maintainability and repository organisation.


## Changes During Development

Throughout the development of UniNotes, several changes were made to improve the functionality, reliability, maintainability and organisation of the application.

Although the initial project planning provided a foundation for development, some changes were necessary as technical problems and additional requirements were identified.

### Changes to Database Configuration

During local development, UniNotes used SQLite as its database.

For the production environment, PostgreSQL was configured through Heroku.

This required additional configuration, database migrations and the transfer of existing subject and study note data into the production database.

This change allowed the deployed application to use a persistent production database while maintaining a simpler database configuration for local development.

### Changes to Note Card Images

During development, an issue was identified with the display of note card images.

A fallback image solution was introduced to improve the presentation of note cards when the required image was unavailable.

This helped improve visual consistency across the application.

### Changes to Automated Testing

During automated testing, an issue was identified involving Django's static file manifest configuration.

The testing configuration was updated using a separate `TEST_STORAGES` dictionary and Django's `override_settings()` functionality.

This allowed the automated tests to use a storage configuration that was more appropriate for the testing environment.

Further information about the issue, correction and retesting process is available in the [Testing and Evidence](testing.md) documentation.

### Changes During Deployment

Several technical issues were identified during the deployment of UniNotes to Heroku.

These included:

- Django host configuration errors.
- Missing database tables.
- SQLite being used instead of PostgreSQL.
- Missing subject and study note records.
- Problems relating to PDF files.

These issues required further investigation and changes to the application configuration and deployment process.

Detailed explanations and supporting evidence are available in the [Bug Fixes and Deployment](bug-fixes.md) documentation.

### Changes to Documentation Structure

As the project developed, the amount of supporting documentation increased.

To improve readability and navigation, the documentation was organised into separate Markdown files within the `docs/` directory.

The main README provides links to these individual documentation files.

This approach made it easier to separate technical explanations, project planning, testing evidence, design decisions and deployment documentation.

### Evaluation of Changes During Development

The changes made throughout development demonstrated the importance of adapting the project when technical problems or additional requirements were identified.

Rather than relying entirely on the initial implementation, I reviewed problems and made changes where necessary.

This helped me develop a better understanding of Django, database configuration, automated testing, deployment and software maintainability.


## Version Control Evaluation

Using Git and GitHub throughout the development of UniNotes helped me maintain an organised development process.

One of the main benefits of version control was the ability to maintain a historical record of changes made to the application.

Structured commit message prefixes, such as `docs:` and `chore:`, helped me distinguish between documentation updates and general maintenance tasks.

GitHub also provided a central remote repository where the project files, documentation and development history could be maintained.

The use of a `.gitignore` file supported repository organisation by excluding unnecessary local files and potentially sensitive configuration files.

### Areas for Future Improvement

Although Git was useful throughout the development of UniNotes, there are several areas where I could improve my version control practices in future projects.

These include:

- Using dedicated feature branches for individual development tasks.
- Making smaller and more focused commits.
- Using a wider range of structured commit message prefixes.
- Linking commits to project tasks and GitHub issues.
- Using pull requests to review changes before merging them.
- Introducing automated testing through continuous integration workflows.

These improvements could help make future projects easier to maintain, review and develop collaboratively.

### Overall Evaluation

Overall, Git and GitHub played an important role in the development of UniNotes.

The use of version control helped me organise the project, maintain a record of development activities and manage changes to the application and its supporting documentation.

The experience also helped me develop practical version control skills that can be applied to future software engineering projects.
