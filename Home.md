<p align="center">
<img src="https://s14.postimg.org/nomm2dddd/Screen_Shot_2018-04-04_at_4.43.02_PM.png" width=40%>
</p>

Welcome! What is **Backyard Safari**? Well, its a online interactive game, built on node, react and MongoDB to allow users to log in, upload pictures, including those from their environment and "*duel*" others in the game to see if they have pictures of matching items. 

### Overview of Project
At the forest level, this application will allow people to form games with a "master" person who identifies an animal and its name by an uploaded picture of it. The challenger of the game then have to find a pictuer of that animal and upload itself into the game. The master will then be able to see the uploaded pictures and make a decision based upon the picture whether the challenger "win" the session or not. Several of these games going on in parallel.

### Working version
You can access a working version [here](http://ec2-18-188-26-9.us-east-2.compute.amazonaws.com:5000).

### Index of Wiki
Here is an index of our Wiki:
* [Iteration Planning](https://github.com/mawe6437/CSCI5828_BackyardSafari/wiki/Iteration-Planning)
* [System details](https://github.com/mawe6437/CSCI5828_BackyardSafari/wiki/Backyard-Safari-Details)
* [Project Overview](https://github.com/kenbod/5828_S18/wiki/Backyard_Safari)
* [Testing with Mocha and Chai](https://github.com/mawe6437/CSCI5828_BackyardSafari/wiki/Code-testing)

### Roadmap
A general roadmap of the features is below. 

|Feature|Status|ETA|
|:---:|:---:|:---:|
|Log in and log out | **Complete** | N/A |
|Image upload and storage | **Complete** | 13 April 2018 |
|Game create and store| **Complete** | 20 April 2018 |
|Dueling capability | **Complete** | 27 April 2018 |
|Scoring capability | *In Progress* | 30 April 2018 |
|Image recognition | *In Progress* | *TBD* |

### Sprint
#### SPRINT 1 UPDATE
   In the first Sprint, Ryan was able to create a login page, Bill was able to find a stub for the MongoDB code and Matt and Hansol integrated the project and added a prototype for the upload page. 

#### SPRINT 2 UPDATE 
   During this Sprint, the following functionality was created and tested:
   - create a game
   - view my games
   - search games

#### SPRINT 3 UPDATE
    For the final Sprint, the main functionality of the project was finished.  This includes:
    - Submitting a challenge image for a game
    - Accepting/Rejecting a challenge image
    - Deleting a game
    - Deleting a challenge image
    - Event log
    - Points system 