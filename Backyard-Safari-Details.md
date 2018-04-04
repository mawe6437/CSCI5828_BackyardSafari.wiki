Backyard safari is a relatively simple [node.js](https://nodejs.org/en/), [react](https://www.npmjs.com/package/react), [mongoDB](https://www.npmjs.com/package/mongodb) application, which utilizes a [Amazon Web Services EC2 virtual machine](https://aws.amazon.com/ec2/) instance to host the react front end and server. 

Technically, the react front end renders the website to the user, interpreting interactions and commands and sending those commands via a separate port (currently 3002) to the server backend, running separately. A react front end API interprets commands such as 'Create Account', 'Sign in with password', 'upload', etc. and sends an HTTP request to the server backend via the node [fetch module](https://blogs.missouristate.edu/cio/2016/01/14/fetching-data-over-http-with-nodejs-using-node-fetch/). The server API receives these HTTP requests and routes them appropriately according to the need or request. Database queries are passed to functions that either create new MongoDB entries or parse queries with currently present entries in the database. The MongoDB is stored via a separate MongoDB hosting service [mLab](https://mlab.com). mLab allows us (the developers) to easily visualize data entered and manage entries for testing.

Log in and account creation is supplemented with [bcrypt](https://www.npmjs.com/package/bcrypt) to create user specific login tokens to assist with securely managing account sessions with the app. 

The current database containers are generally organized as follows:
1. Users:
_UserID_,
_Email_,
_Password_
2. Images
_ImageID_,
_GameID_,
_UserID_,
_uploadDate_,
_Description_
3. Games
_GameID_,
_MasterUserID_,
_ChallengerUserID_,
_MasterImageID_,
_ChallengerImageID_,
_StartDate_,
_IsFinished_