This is a guide on how to contribute to the Coding Garden Community App. In here,
you will find all the information about opening issues, pull requests, and
getting involved. This is a beginner friendly project and all are welcome to
help! We are happy to take on any and all skills you may bring to the garden!
Please take a look below at our cultivated resources and see where to start.
Have fun and happy coding!

## Table of Contents

- [Onboarding Videos](#onboarding-videos)
- [Opening issues](#opening-issues)
- [Documentation](#documentation)
- [Submitting features](#submitting-features)
  - [Forking the repository](#forking-the-repository)
  - [Setting up the Local Environment](#setting-up-the-local-environment)
  - [Creating a Pull Request](#creating-a-pull-request)
- [Code of Conduct](#code-of-conduct)
- [Where to get help](#where-to-get-help)

## Onboarding Videos

See the playlist of videos here to learn about Agile, Scrum, Git Workflow, Feature Branches and Code Reviews: https://www.youtube.com/playlist?list=PLM_i0obccy3voD9_8ppocb5c8cZ6ndfA9

## Opening Issues

All bug reports or feature requests are managed with GitHub Issues. If you want
to submit an issue just go to
<https://github.com/CodingGardenCommunity/app-wiki/issues/new> and fill out the
template.
>Additionally, opening a Trello card along-side the Github Issue will help the solution progress more efficiently.

---

## Documentation

If you are a developer and want to check out the documentation you can check it
out at ????.

## Submitting Features

This next section will outline the steps you need to take to improve the app.

### Forking the repository

If you want to make an edit you first need to fork the corresponding repository.
This will create your own copy of the repo at your Github namespace. Now you can
clone or directly download it your machine.

After cloning your repository to your local machine you want to create a new branch
to work on. You can create a new branch with the command `git checkout -b
branch-name`. Now you can start setting up your local environment to start
coding :tada:

### Setting up the Local Environment

Check out the README.md of the project to see how the project can be built
locally.

---

or:

All projects are built on NodeJS. If you haven't installed NodeJS you can do so
on [the official website](https://nodejs.org/en/). After this just enter the
directory of the repository with your favourite shell and type `npm install` (or
`yarn install`).

Here comes project specific description:

- Database
  - Mocking
  - Setting up local db
- Environment variables
  - Copying .env-sample and setting values
- Other prerequisites

After those steps you can start the applications with `npm run start` / `yarn
dev` / `whatever`.

### Creating a Pull Request

Before creating the pull request please make sure, that all tests pass. To run
the complete test suite run `npm run test` / `yarn test`.

The tests consist of [linting](https://eslint.org/),
[unit](https://mochajs.org/) and
[end2end](https://lmgtfy.com/?q=native%20testing%20framework) tests.

The first checks if the code style is according to the [code style
guidelines](http://LINK-HERE/). The other tests are there to check if the app
behaves as expected. If the tests are failing and you don't know why, feel free
to contact a project owner.

---

## Code of Conduct

Please refer to the full [Coding Garden Code of Conduct](https://github.com/CodingGardenCommunity/app-wiki/wiki/Code-of-Conduct) for community guideline and rules. Basically to sum it up in a phrase, please don't be a jerk. :sparkles:

## Where to get Help

If you have a question about the product please consult the documentation, open an issue, check out the [Discord](https://discord.gg/bPBuk3N) or [Trello](https://trello.com/invite/b/12OHMBYR/8e09fb695253b684ad666323391be54c/coding-garden-community-app) board. We are happy to assist!

## Thank you to everyone involved!