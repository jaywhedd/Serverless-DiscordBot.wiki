**logs my thought process throughout building this project**
## Log 1 on 31/08/26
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


## Log 2 01/09/26
- Today i began with adding and editing my Taskboard for issues on github and learning how to use the issues board on github
   - added new To-Do Issues
   - created and added new sub-issues
   - completed and updated tasks statuses + labels
- For the **codebase:** 
Since i was building on my campus device and not personal i had to create a requirements txt to enable my virtual environment.
  - also built more file order for common pacakge.
  - aswell bugfixed my shh key verfication where git hub was confusing my home device and my campus device by not verifying my commits on        either.
- Last documentised by to-do over the course of the week. 

## Log 3 for both 02/09/26 and 03/09/26
- for both days i focused on structuring the source root of the project to figure out what files ill be creating and where they should live.
- also tweaked the issues-taskboard adding and updating the tickets 
- began stubbing on the common folder, just to establish a skeleton for my code to see how it should be excuted without heavy testing.
- also began on making notes on where i should start with the AWS console which are Dynamo and ssm you can find more info on here [[Planning]]

## Log 4 04/09/2026
- Kinda Standing on business today did alot on the taskboard creating the all the futures tickets i need to complete( don tneed to complete it today) did this to be able to meet my time-goal requirements , added tickets for all my packages in my project.
- Today ultimately starting on aws set up for Dynamo and SSM parameters, then begining to code on my common folder package.
  - began with coding the points for accolades in config.py so i can create the dynamo table
  - began creation of dynamo first time experimenting with a cloud service how exciting!! so first what did was open up dynamodb service, created the table with its keys, after that went into the table after its active and now created a index for the table this is all fort he credit system used in my project to allocate the credits to a bot 
  - created a new data model for project of how i want the accolade system to work "per day, each accolade category can only be awarded to one person, but a person can receive multiple different categories on the same day."
  - so test out the discord and lambda is working i got advice from a friend to test it out first before committing to everything so i need to do a simple end to end integration of a "hello world" command, this proves the bot can authenticate, communicate with lambda over the internet
           - began the coding in the verify and handlers for this 
  - as well as i updated my securties for the project and added a gitnore execute
  - Finally committed the signatures for ssm paraments and ping handler and begining of lambda.zip  

## Log 5 07/09/2026
- Today i continued the bot test server to test deployment of my aws console work and it succeeded!
  - began with creating a lambada function, then created a Api gateway for the discord bot
  - also added to the discord developer tools by setting the endpoints and Autho for my bot .
  - created a test server on discord 
  - then built a command registry script so my discord can register my commands and the testing was successful and the bot responded how it should have!
- Now i plan on adding script build for lambda so u i dont need to manually zip them into the console every time i add or change commands.
- now i need to intergrade my bot logic i have prepared for my bot to do !!
- also bug fixed my IAM role region which caused a error in deployed for bot.
- **Worked on:** Hello-world /ping integration test end-to-end
- **Progress:** Full pipeline working Discord PING handshake verified, /ping 
command registered and responding live. Fixed an IAM policy region mismatch 
 that was blocking SSM access.
- **Blockers/issues:** IAM policy ARN region mismatch, resolved via CloudWatch Logs debugging
- **Next up:** Implement /accolade, /leaderboard, /credits commands with real DynamoDB logic

## Log 6 08/09/2026
- Today im focusing on doing the skeleton for the rest of the work that is needed to begin my bot logical 
- Closing tickets from my other that have been completing.
- not much work done today.

## Log 7 11/09/2026
-The final sprint of the project is being done!! been of doing documentisation and dealing with sprain in my wrist. but now back to business.
 - Today i finalised my bot logic and began coding the tables on dynamodb.
 - Also decided to code and implement the structure of the project commands added parse and validate Discord interaction options, enforce daily accolade limits, update weekly credits, and return user-friendly command responses.
 - Also implemented the configs. used in the project to register my commands for discord.
 - Also established the gateways connection for the commands for the lambada so that the commands are useable as slash commands
- Dispatch accolade, credits, and leaderboard interactions to their handlers, standardize API Gateway responses, and register the new guild command definitions using configured accolade categories. Update finalize documentation to clarify weekly credit resets.

## Log 8 14/09/2026
- The finish line is right there and it's time for me complete this project!!
  - finally finished the code from all my stubbing in finalized lambda
  - created event bridge, and new finalize lambda roles and functions.
  - updated my local .zip deployment for lambda
- Tested my bot and its features and works well had to set up my Discord developer Tools an make my server a community to gain access to role_ids

## Log 9 15/09/2026
- Final log 
  - Updated the documents and read me with latest updates
  - create a short presentation 
  - filming of YouTube video
### Final Thoughts:
- I really enjoyed the creation of the project and my first time ever utilizing cloud services was an exciting journey but i ask myself? would i do something different?? The question is yes I'd love to advance my project and potential start using credits on aws console to just explore that side of the AWS console, initially i planned of making it more advanced and adding more securities and table with bigger features but that would cost more money and would have need more credits haha.. but for my final statement this was a fun journey abit crazy at times trying to remember all the new concepts learnt along the way but I am PROUD!!
