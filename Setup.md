1. Build project using gradle
2. Set your environment variables to match your client frontend ones:

          Where server host is and on what port you can access it:
          for example:
          set CLIENT_ADDRESS_HIDDEN=http://localhost:3000

          What is your client id (make sure it is long, unique and secure)
          for example:
          set CLIENT_ID_HIDDEN=M123fa4gGj5jaFG4g

          What is your client secret (make sure it is long, unique and secure)
          for example:
          set CLIENT_SECRET_HIDDEN=MAasdfSDFAas56SDF12tj5jaFG4g

3. Then in order to start server run at ./gradlew[.bat if windows] bootRun