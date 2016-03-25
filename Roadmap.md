Refer to #41 for context + discussion

pre-alpha versioning: `0.x.x`

#### Alpha [#51](https://github.com/sfbrigade/brigadehub/issues/51)

1:1 feature parity with the current CfSF website. We build it as a replica, using the tools we have and implementing the appropriate content-management systems to maintain it as it is, but using the new auth and adding an admin backend. This will take the load off the W&T team for updating the content of the website, and at the very least, will be a good standalone application in its own right. Architecture should be built with additional features in mind, but focused on current website functionality. During this time, we should also be reaching out to other brigades, and seeing *what it would take to entice them* to make the move to brigadehub, and start adding those features to the next iteration enhancements.

The scope/goal for this release would be to replace the current CfSF website fulltime. Timeline currently is April 21st (refer [milestones](https://github.com/sfbrigade/brigadehub/milestones))

versioning: `1.x.x-alpha`, `1.x.x-alpha.x`, etc. (following [semver](http://semver.org/))

##### List of features

- [ ] A working landing page + CMS updating [#54](https://github.com/sfbrigade/brigadehub/issues/54)
- [ ] A working about page + CMS updating [#55](https://github.com/sfbrigade/brigadehub/issues/55)
- [ ] A working events page + CMS updating [#56](https://github.com/sfbrigade/brigadehub/issues/56)
- [ ] A working blogging platform + CMS updating [#57](https://github.com/sfbrigade/brigadehub/issues/57)
- [ ] A working projects list + CMS updating [#58](https://github.com/sfbrigade/brigadehub/issues/58)

#### Beta

We expand out features to include user onboarding, project matching, and any other additional functionality not currently present in website. This would include 1-click deployment to heroku, docker imaging, and any other devops-easing functionality as well. Theming should be included in this release. We should also be reaching out to other brigades during this time to see if anyone is willing to start playing with the application, and getting quality beta feedback for usage/features.

The scope/goal of this release would be to replace between 2-5 brigades websites, or at least have them install it to play with it. Timeline June 9th 2016

versioning: `1.x.x-beta`, `1.x.x-beta.x`, etc. (following [semver](http://semver.org/))

#### Live

We expand our outreaching efforts, and try to get brigades across the globe to adopt the platform, actively talking with other leadership teams, and making sure to support/help when issues arise. We should be expanding out the theme library, with up to 5-6 separate themes for brigades to choose from, and perfect the deployment pipeline for the application. Additional discovery and feature expansion can be made after this point.

The scope/goal of this release, while lofty, would be to replace the websites of all brigades, or as many as we can get to adopt it. Timeline  Aug 16th 2016.

versioning: `1.x.x-rc.1`, `1.x.x`, etc. (following [semver](http://semver.org/))