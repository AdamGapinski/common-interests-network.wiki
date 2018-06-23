### Go to root path of your project directory and do:
1. heroku login
2. heroku create app-name-backend
3. Add new properties at resources: application-remote.properties with your remote client frontend address.
4. commit your changes to your local branch f. e. herokuBranch
5. make sure application.properties doesn't replace address profile with this line spring.profiles.active=local
6. add remote profile at heroku config variables:
heroku config:set SPRINT_PROFILES_ACTIVE=remote
7. git push heroku herokuBranch:master