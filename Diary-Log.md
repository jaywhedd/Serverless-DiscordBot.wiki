**logs my thought process throughout building this project**
## Log 1 on 31/08
 - There are previous logs I would like to add among this but were made before I created this wiki.
 So, if we start within the beginning of this project a breakdown of steps I did was:

- Learn the AWS console

- Brainstorm potential project ideas

- went with discord bot something familiar I've used before

- Began the planning process around the project. **I did this by:**
   - discovering the tools I need to build it
   - learning the services which must be used on AWS
   - checking on the platform I need to use of discord
   - Breakdown the type of bot I want to build 
   - based of the break down I cross-check securities for the bot and initialized an architecture for it check [[Architecture]] for it
   - Aswell as through the course of a couple days planned and created this wiki on how I would build this project
- Codebase:
 Began building the venv(virtual environtment) and added what i needed added packages which is used
  - Scripts which brought along all the dependencies need which are:

    - `boto3` 1.43.83 — AWS SDK, needed for DynamoDB/SSM calls from the Lambdas

    - `PyNaCl` 1.6.2 — provides the `nacl` module, needed for Ed25519 signature verification

    - `requests` 2.34.2 — needed for calling Discord's REST API

    - Plus their transitive dependencies (botocore, urllib3, certifi, cffi, etc.) which pip pulled in automatically
  - Starting a source root/package


## Log 2