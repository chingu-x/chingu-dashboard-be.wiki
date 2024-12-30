## Tech Stack
Database: [PostgreSQL](https://www.postgresql.org/)
<br/>
ORM: [Prisma](https://www.prisma.io/)
<br/>
Authentication: [Passport](https://www.passportjs.org/)
<br/>
Languages: [TypeScript](https://www.typescriptlang.org/)
<br/>
Backend framework: [NestJS](https://nestjs.com/)

## Hosting

Database hosting: [Railway](https://railway.app/)
<br/>
Hosting: [Railway](https://railway.app/)

## Database model 
> [!NOTE]
> These are not well maintained, best to look at the [schema files](https://github.com/chingu-x/chingu-dashboard-be/tree/dev/prisma/schema) 

[dbdiagram.io](https://dbdiagram.io/d/Chingu-Dashboard-DB-6524abd5ffbf5169f05b944b)
<br/>
[dbdocs.io](https://dbdocs.io/dashboard-be/Chingu-Dashboard-Database)

## Deployed URL and DATABASE_URL
on clickup

## Environment Variables
`AT_SECRET`, `RT_SECRET` can be anything
<br/>
`MJ_ keys` please refer to [Mailjet](Mailjet)

`.env` for dev
<br/>
`.env.test` for testing

## Setting up

Optional but recommended:[Docker Desktop](https://www.docker.com/products/docker-desktop/) 
<br/>
clone the [repo](https://github.com/chingu-x/chingu-dashboard-be)
<br/>
Setup following the [readme](https://github.com/chingu-x/chingu-dashboard-be/blob/dev/README.md)


## Learning Resources 
[External Resources](https://github.com/chingu-x/chingu-dashboard-be/wiki/External-Resources)

## Git Workflow
We develop on the `dev` branch, and every few sprints, we will merge into `main` which is our production code, depending on the amount of changes

1. Clone the repository (https://github.com/chingu-x/chingu-dashboard-be)

2. Create a branch on the task you're working on <br/>
We use the following branch naming convention - `type/task`. For example, `feature/solo-project-post-endpoint` or `chore/upgrade-nestjs`

3. Make, Stage, commit and push changes <br/>
It's a good idea to frequently push your code to remote, e.g. after each commit or when you finish your work for the day.
See [#ConventionalCommit and #SquashCommit](https://github.com/chingu-x/chingu-dashboard-be/wiki/Getting-Started#squash-commits-and-conventional-commits)

4. Update changelog (see [#Changelog](https://github.com/chingu-x/chingu-dashboard-be/wiki/Getting-Started/_edit#changelog))

5. Make a PR <br/>
Ensure the branch has all the latest `dev` branch changes, by pulling `dev` and merge into your working branch

6. Request 2 reviewers <br/>
Please prioritize PR reviews over your current task(s)

7. Address Feedback and re-request review if needed


## Changelog 
> [!IMPORTANT]
> With the addition of release please github actions, there will be no need to manually keep a changelog, but we will keep updating the changelog manually during the transition period, until we're happy with the release please generated changelog entries

We keep a [change log](https://github.com/chingu-x/chingu-dashboard-be/blob/dev/CHANGELOG.md), latest changes should be added to the bottom of the `#unreleased` section, while releases are listed in descending order (with the latest release at the top)

For more information, refer to https://keepachangelog.com/en/1.1.0/

## Squash Commits and Conventional Commits
As suggested by [release please](https://github.com/googleapis/release-please?tab=readme-ov-file#linear-git-commit-history-use-squash-merge), we use [squash commit](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) following the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) standard

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Breacking changes will be denoted by appending `!` after the `type/scope`
