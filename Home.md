# Welcome to the Marqetplace Vue Frontend Wiki!
![](https://github.com/senior-design-marketplace/vue-typescript-client/blob/master/public/assets/header.jpg)
## Pages
### General
[Home](../wiki)  
[Router](../wiki/Router)  
[Store](../wiki/Store)  
[API Calls](../wiki/API-Calls)  
### Components
* TODO
### Views
* [404](../wiki/404-View)
* [About](../wiki/About-View)
* [Dashboard](../wiki/Dashboard-View)
  * [My Projects](../wiki/My-Projects-View)
  * [Applications](../wiki/Applications-View)
  * [Invites](../wiki/Invites-View)
  * [Inbox](../wiki/Inbox-View)

## Workflow, Continuous Integration, and Deployment
### Running locally
1. `git clone` the repo locally.
1. cd into the directory and run `npm i` to install required modules.
1. The Vue service can then be run locally using `npm run serve`.
1. If you navigate to the url provided in the terminal (typically `http://localhost:8080/`) you will see a hot-loaded version of your local development build.
1. You can run the linter using `npm run lint`. This is very useful for automatically making the code up to the coding standards put in place.
### Pushing changes
This project follows the `local dev -> staging -> production` workflow.  

It is recommended to make separate branches for each feature or feature subset. After your changes are run by Travis CI and are passing you can open a new pull request onto the staging branch. If the pull request is accepted, Travis CI will run and deploy the build on the [staging environment](http://marqetplace-staging.s3-website-us-east-1.amazonaws.com/).  

If the build is stable and runs as expected, then you make a pull request onto the master branch. Make sure to link issues to the pull request to master so that the issues are closed upon merging. Travis will then build and deploy on the [production environment](http://marqetplace-production.s3-website-us-east-1.amazonaws.com/).  

Your changes are now on the live version of Marqetplace. However, it may take up to a day for CloudFront to update [marqetplace.xyz](https://www.marqetplace.xyz/). This can be pushed immediately by invalidating the version that is currently on CloudFront, forcing the new version.