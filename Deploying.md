# Deploying to Heroku
## Initial Deploy
  * Clicking the 'Deploy to Heroku' button on the Readme.md is the fastest way to get up and running with Brigade Hub on Heroku

## Subsequent Deploying
  Once you have your Brigadehub up and running the next goal is to set yourself up to be able to deploy updates and customizations easily.  The first step of this is going to be forking the main brigadehub project to a personal or organizational repo that you control.  
* Go to [Brigade Hub Page](https://github.com/brigadehub/brigadehub) and click the fork button in the upper right hand corner.  
* Choose what orginization or personal repository you would like to fork to.  This now gives you a copy of Brigade Hub that you have admin rights to.
* Now go back to your Heroku management page by logging back into Heroku.  
* Choose the application you did the initial deploy to and go to it's management page.  
* Choose the 'Deploy' button, this will show you the options for deploying to Heroku.  
* Choose the 'Github' option and select the repository that you forked Brigade Hub to earlier.  
* Type 'Brigade' into the search box and click search.  
* Click the 'connect' next to the brigadehub repository.  

Now going forward you will be able to update your Brigadehub by first merging any changes made to the main repository using the github interface and then clicking the 'Deploy Branch' button in Heroku.