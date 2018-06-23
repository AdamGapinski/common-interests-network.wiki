1. Build project using gradle
2. Copy application.properties to application-local.properties which is ignored by gitignore
3. In your application-local.properties you need to change below values to match client config:
> client.address= (f.e. http://localhost:3000)
> client.id= (some unique random id M123fa4gGj5jaFG4g)
> client.secret= (some unique random secret K4y436gadfgSGDFGadf)
4. Then in order to start server run at ./gradlew[.bat if windows] bootRun