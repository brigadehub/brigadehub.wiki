## Adding new features

This section includes advice on how to build new features for the project & what kind of process it includes. 

* This is how we like people to add new features:
  - Check in the issue tracker and make sure it's not already there
  - Open a new issue asking presenting the feature
  - Be aware that not all feature requests will be accepted, though we will do our best to accomodate
* Here are some specifics on the coding style we prefer:
  - We use [feross/standard](https://github.com/feross/standard) for JS style
  - We use [CSScomb](http://csscomb.com/) for CSS styling (refer to `.csscomb.json` in the root of the project)
* This is how you send your pull request:
  - If you are already part of the sfbrigade team:
    - Create a new `feature/<feature-name>` branch in the repo
    - When ready, open a pull request into `edge`
  - If you are not yet part of the team:
    - Fork the repo
    - make the desired changes, ensuring you fetch from upstream regularly
    - When ready, open a pull request into `edge` on upstream
  - Merge conflicts are the responsibility of the PR opener to resolve.
* You should include the following tests:
  - Unit - granular tests making sure the individual functions of your addition work properly. This will include a `*.tap.js` file
* These are we hope you include in your pull request description:
  - Make sure to list the feature additions, removals, bug fixes, etc.
  - Please include any relevant screenshots if effecting the view

Don’t get discouraged! We estimate that the response time from the
maintainers is around: 24-48 hours

### Branch Naming Format

We use [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) for branch naming, which follows the following format:

```
<type>/<branch name>
```

`branch name` should be something describing the actions being taken in the branch, **not your username**. The following `types` are used in this project:

- `release/`: For official releases
- `hotfix/`: for making fixes off a previous release
- `bugfix/`: for making fixes for a current bug
- `feature/`: for adding features to the system
- `docs/`: for making changes/updates to documentation

These branch naming standards are being enforced on `precommit` via [`careful`](https://github.com/nijikokun/careful)

### Commit Message Format

This project adheres to the [AngularJS Commit Message Conventions](https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#-git-commit-guidelines)

Each commit message consists of a mandatory **header**, an optional **body** and an optional **footer**.  The header has a special
format that includes a **type**, a **scope** and a **subject** ([full explanation](https://github.com/stevemao/conventional-changelog-angular/blob/master/convention.md)):

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

No worries if this format is new to you, try using [commitizen](https://github.com/commitizen/cz-cli) to streamline the commit messaging. This project checks message format on commit using [validate-commit-msg](https://github.com/kentcdodds/validate-commit-msg), so if your commit fails, please address the issues in the commit message and try committing again.

#### Patch Release

```
fix(pencil): stop graphite breaking when too much pressure applied
```

#### ~~Minor~~ Feature Release

```
feat(pencil): add 'graphiteWidth' option
```

#### ~~Major~~ Breaking Release

```
perf(pencil): remove graphiteWidth option

BREAKING CHANGE: The graphiteWidth option has been removed. The default graphite width of 10mm is always used for performance reason.
```
# Bug triage

This section explains how bug triaging is done for brigadehub. Help beginners by including examples to good bug reports and providing them questions they should look to answer. 

* You can help report bugs by filing them here: https://github.com/sfbrigade/brigadehub/issues/new
* You can look through the existing bugs here: https://github.com/sfbrigade/brigadehub/issues

* Look at existing bugs and help us understand if
** The bug is reproducible? Is it reproducible in other environments (browsers)? What are the steps to reproduce? 

* You can close fixed bugs by testing old tickets to see if they are
happening
* You can remove duplicate bug reports

# Documentation

Code needs explanation, and sometimes those who know the code will have trouble explaining it to someone just getting into it. 

# Community 

If you are a brigade that wants to help out with brigadehub, you can create a synced #brigadehub channel in Slack by going to the following link: https://slackline.io/shared_channels/mmigV0dcH_WpIfLnMA567g

Most of our immediate conversations happen here. For more pressing matters, we try to set up Google Hangouts, and each week at SF Hack night, we set up a video Hangout for standup. Please let us know if you would like to join that.

Otherwise, feel free to open a discussion via Github Issues, and we can get back to you soon! Here are some other things you can do to help out:

* Create an example of the project in real world by building something or
showing what others have built. 
* Write about other people’s projects based on this project. Show how
it’s used in daily life. Take screenshots and make videos!


# Your first bugfix
This section should help a person get started with their very first bug fix and thinking through the problem.

* If you have further questions, contact:

This contributing file template is from [contribute.md](http://contribute.md/).


#### Before starting

- Have the application [installed](https://github.com/sfbrigade/brigadehub/wiki/Development-Install) and running locally on your machine
- Have [Zenhub](https://www.zenhub.io/) installed in your chrome browser so you can see both the Epics and the Boards we are using
- Have looked through and understand the [Brigadehub Roadmap](https://github.com/sfbrigade/brigadehub/wiki/Roadmap) and the feature list for the current release push.
- Have joined the SFbrigade Github org ([join by clicking here](http://c4sf.me/joingithub))

#### When you are ready to start

This application has a lot of moving parts, and we're working hard to make sure those parts are fitting together nicely. If you have any questions, please don't hesitate to ask.
