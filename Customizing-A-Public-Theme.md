In order to create a customized theme for your public viewers you will have to fork the [theme-public-c4sf](https://github.com/brigadehub/theme-public-c4sf) project, push your forked project up to NPM, add your new theme as a dependency to a copy of the base BrigadeHub project that you created when you [deployed](https://github.com/brigadehub/brigadehub/wiki/Deploying#subsequent-deploying) the app, and then make a change to your database to point to that new theme.  The following steps should guide you through the process.

## Forking the Theme Project

## Pushing your Project to NPM
* Open the package.json in your newly forked copy of the themes project
* Edit the "name" from "brigadehub-public-c4sf" to a new name that will be unique to your group...i.e. "brigadehub-public-openSavannah"
* Follow [these instructions](https://docs.npmjs.com/getting-started/publishing-npm-packages) to publish your pacakage to NPM

## Add your Theme as a Dependency
* In your forked BrigadeHub project open up the 'package.json' file
* Add a dependency under "brigadehub-public-c4sf": "^0.3.15" that is your newly created npm package.  i.e. "brigadehub-public-opensavannah": "^0.3.15"

## Deploy your app

## Make changes to your database
* Open your Application's manage page in Heroku
* Click on the 'mLab MongoDB' add on in your manage page to edit the Mongo instance for your application
* Open the 'Brigades' collection by clicking on it
* Click the little pencil icon to edit the record
* In the "theme" record there will be a "public" property that is set to "c4sf", change "c4sf" to the last part of what you named your theme, "openSavannah" in our example.
* Click "Save and Go Back"

## Restart your Dynos for changes to take effect
* In the upper right hand corner of the Heroku page click the 'More' button
* Under this there should be a 'Restart all Dynos' option, choose this to restart your dynos

