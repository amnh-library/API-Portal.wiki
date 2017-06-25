### Dev Deploy

The first step of staging a deployment to development is to make sure that the master branch is ready for a release from the dev branch. When your dev branch is ready, follow the instructions below to merge master into dev (which keeps the master branch clean):

    (on branch development)$ git merge master
    (resolve any merge conflicts if there are any)
    git checkout master
    git merge --no-ff development

Now that master is ready to deploy, proceed to the dev server and run:

    cd API-Portal
    git pull origin master

Next you will run these commands to stop and start the API as a service in systemd:

    /bin/systemctl stop nodejs-api.service
    /bin/systemctl start nodejs-api.service

The API should now be running, and the web server should already be pointing at it on http://api-dev.library.amnh.org.

### Production Deploy

Please contact IT to schedule a production deploy using standard call center procedure. When the dev server is tested and ready, IT will mirror dev into production.