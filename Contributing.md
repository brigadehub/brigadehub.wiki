#### Before starting

- Have the application [installed](https://github.com/sfbrigade/brigadehub/wiki/Development-Install) and running locally on your machine
- Have [Zenhub](https://www.zenhub.io/) installed in your chrome browser so you can see both the Epics and the Boards we are using
- Have looked through and understand the [Brigadehub Roadmap](https://github.com/sfbrigade/brigadehub/wiki/Roadmap) and the feature list for the current release push.
- Have joined the SFbrigade Github org ([join by clicking here](http://c4sf.me/joingithub))

#### When you are ready to start

This application has a lot of moving parts, and we're working hard to make sure those parts are fitting together nicely. In whole, the Alpha version of brigadehub that we're shooting for has 7 main parts:

- Landing page
- Events list
- Projects list
- Individual Project Profiles
- Blog list
- Individual Blog Posts
- Contact/About

If an issue is already assigned to someone, please make sure to check in with them either on slack or here on github before working on that, so as to prevent duplication of efforts.

If you are working on a feature that is not currently listed in the GH issues list, make sure it falls within the alpha list at [#51](https://github.com/sfbrigade/brigadehub/issues/51), or check with @therebelrobot to see if it's already there. If not, open an issue for it before beginning work.

When you begin working on a feature, assign the issue to yourself so others know you are working on it.

Any features you want to work on should be done in a `feature/<feature-name>` branch, branched from the `edge` branch, where `<feature-name>` is a short description of the change (perhaps the issue title).

#### When you are finished

- Make sure to run `npm test` locally, and resolve any linting issues that may be present.
- when ready to merge in, a PR should be opened from that branch into `edge`. This PR needs to be reviewed by at least 1 other person ***DO NOT MERGE YOUR OWN PRs***
- You should be regularly `git merge edge`ing while you're working, so you have an up-to-date version you're working on. 
- Any merge conflicts are primarily the responsibility of the PR opener to resolve. 
- If what you are working on includes layout / styling changes, please include screenshots of the changes made (if you're on Mac, try using [Mac2Imgur](https://github.com/mileswd/mac2imgur). It's pretty rad.)

To coordinate with the current team or for help in installing/running, join us on [SFBrigade Slack](http://c4a.me/cfsfslack) on the `#brigadehub` channel, or reach out to me on the `#sfbrigade` IRC channel on freenode.

## Contribution Guidelines

If something is unclear, confusing, or needs to be refactored, please let me know.
Pull requests are always welcome, however, please open an issue before
submitting a pull request. This project uses
[feross/standard](https://github.com/feross/standard) with a
few minor exceptions. If you are submitting a pull request that involves
Jade templates, please make sure you are using *spaces*, not tabs. Please also ensure
your styling matches the `.csscomb.json` file included with the project.
