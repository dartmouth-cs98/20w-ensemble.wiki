* Sprint #1 Retrospective: 
    * members in attendance:
        ![selfie proof of meeting]()
        - [x] James Lee
        - [x] Ryan Hyun
        - [x] Marshall Peng
        - [x] Bryan Shin
        - [x] Myles Holt
        - [x] Soohwan Park
    * what worked well
        * We delegated tasks well and were able to work independently successfully.
        * We were able to integrate oculus into the unity project and have it work for all members.
        * There were few merge conflicts and those that did come up were not significant.
        * Our general workflow was managed well and we were able to adapt to newly found difficulties in our issues.
    * what didn't
        * We had trouble structuring the project in GitHub. Going forward we need to work on keeping only necessary files in Github, and finding a way to efficiently merge changes made between members.
        * We had some trouble working with Maya.
        * Oculus hands, which is an important feature in our application, is buggy.
        * The score following team had difficulty with understanding the Markov model papers and couldn't deliver an implementation this week. 
    * self assessment on progress
        * where are you in relation to progress towards product and milestones? 
          * We are on track in terms of the Unity and Modeling side of the application. We have basic models for most the things in the concert hall, which we plan to improve upon throughout the coming weeks. We are about 15% done to creating a basic demo for the front end.
          * For the score following algorithm, we have found many different approaches and are considering pivoting to a different one to have a higher chance of meeting our MVP goals. The Markovian models that we started with are becoming harder to implement as we delve deeper into the literature. A reinforcement learning approach seems more feasible at this point given that we can access a library with robust components using intuition described in a well-updated paper.
          * give an estimate of how far towards your goals you are, do you think you're on track? 
        * lay out *each* of the following weeks till end of term with brief goals for each
          * current week:
              * create front and back stage models.
              * create instrument models.
              * decide on a model to train musical data on
          * week 7:
              * create audience and audience hall models
              * create user flow within unity (buttons, selecting instruments, etc.)
              * tweak any components of the model unsuited to musical accompaniment and conduct testing using MIDI instruments
              * understand how to dissect MIDI files and read messages as testing data for the model
              * work with detecting monophonic real-time pitch
          * week 8: goals, etc
              * create audience member movements and animations
              * Optimize the model and wrap it in a companion script to run in tandem with the Unity project
              * understand and implement polyphonic pitch detection
          * week 9:
              * create orchestra members
              * improve all created models for demo
              * Separate audio channels for the ensemble members' accompaniment to come from different sources
    * briefly summarize any other topics/discussions
        * We discussed whether or not we should move Unity assets to Unity for Github as some assets exceed Github's limit for file uploads (100MB). 


* Retrospective on Sprint #2: 
    * members in attendance:
    * ![](https://i.imgur.com/9xIGPjz.jpg)


        - [x] James Lee
        - [x] Soohwan Park
        - [x] Marshall Peng 
    * **what worked well**
        * Continued to make progress on VR environment modeling in separate scenes so that each member was able to work independently
        * Determined that the reinforcement learning based techniques described in Henkel et al. are probably not going to be a viable option for our time frame and our requirements. 
            * Although the techniques described show a lot of promise, in absolute terms, the current state of the art isn't accurate enough to be a reliable accompanist. 
        * We were able to get a form of polyphonic pitch detection working.
        * Everyone in the group now knows Maya, how to generate basic 3D models and give components to those models in Unity
    * **what didn't**
        * Hand motion detection is a more experimental feature than we previously thought it to be. We decided to put this as a secondary/stretch feature and focus on other parts of the program first. 
        * We definitely need to play around with the polyphonic pitch detection more. It suffers a lot from lag as well as noise from outside sources.
    * **self assessment on progress**
        * We need to pick up speed on modeling the concert hall, since we still have a lot of unfinished modeling- such as the audience section of the hall, including audience members.
        * While modeling needs to continue happening, some other components of the program that also need work are MIDI implementation, User Interface, and other functions that belong to the core flow of this program.
        * We started devising potential pivot ideas, such as being able to play music with someone across the globe. 
          * give an estimate of how far towards your goals you are, do you think you're on track? 
          * We are on track to giving a functional demo of our project in Technigala, since the backstage and front stage modeling is nearly completed.
        * lay out *each* of the following weeks till end of term with brief goals for each
          * current week: 
              * Tune parameters of polyphonic pitch detection model
              * Continue to work on implementation of Viterbi's algorithm
                  * Likely a model similar to the one discussed in Rao 2018.
              * Finish MIDI integration between Python and Unity
              * Continue work with modeling
          * week #8: 
              * Finish and optimize Viterbi implementation
              * Finish basic concert hall
              * Finish basic User Interface 
          * week #9: 
              * Finish core modeling
              * Allow the user to follow the flow of the program, including choosing his score and the instrument, and play along with the background music.


* Retrospective on Sprint #3: 
    * members in attendance:
    * https://drive.google.com/file/d/1gfvPbEglwrLEpuTX5pEktihyorEKZO9L/view?usp=sharing
        - [x] Bryan Shin
        - [x] Soohwan Park
        - [x] Myles Holt
        - [x] Ryan Hyun
    * **what worked well**
        * Resolved merge conflicts regarding Unity scenes.
        * We have finalized our model for score-following.
        * The basic backstage scene's functionality is finished
        * Player movement to specified tiles on the floor has been implemented via pinch-gesture recognition.
    * **what didn't**
        * We again had to pivot with respect to our score-following approach. MIDI implementation for our purposes would not be feasible.
        * We are constantly learning that Unity and Git do not go together.
        * Unity's implementation of hand gestures and hand-tracking is buggy and does not allow for the player to exist in any other point than (0,0,0).
        * Syncing orchestra characters with instruments was fine, however when exported as .fbx and reimported, the instrument becomes detached from the parent bones, and the scaling of the instruments is extremely large.
    * **self assessment on progress**
        * We need to find a good workflow where everyone is aware of pushes, pulls, and merges to deal with merge conflicts efficiently.
        * We need to finish the backend algorithm ASAP.
        * We need to carry out tests on real music files.
        
          * week #8: 
              * Finish and optimize tempo following algorithm
              * Integrate algorithm with a script in Unity
              * Finish basic User Interface, including game features, like pauses, replay, 
              * Integrate all of the Unity scenes together so that a player can navigate through the whole game 
              * Create basic animations for the character models
                  * Audience clapping motions
                  * Walking animations for characters (?)
                  * Orchestra motions
          * week #9: 
              * Finish core modeling
              * Allow the user to follow the flow of the program, including choosing his score and the instrument, and play along with the background music.
              * Carefully consider the user flow from the start of the application to ending the application (i.e. creating a seamless user experience through all aspects of the application)





* Retrospective on Sprint #4: 
    * members in attendance:
    * https://drive.google.com/file/d/1iUTC7DnFHK_B7OuNhKhQj95Calb6Qs_S/view?usp=sharing
        - [x] Bryan Shin
        - [x] Soohwan Park
        - [x] Marshall Peng
        - [x] Ryan Hyun
        - [x] James Lee
    * **what worked well**
        * The individual components for the demo are almost complete, including functionality, modeling, and scene flow. With the integration of all the parts and further refinement, the demo is expected to be successful with the user being able to play along with the accompaniment.
        * We have a plan for implementing the score-following algorithm and the dataflow from the python app to the Unity project.
    * **what didn't**
        * We had other plans for implementing the score-following algorithm such as other models and using Flask. These ideas were helpful in deciding the ultimate model for score-following but did take a significant amount of time this term. This caused us to reorganize our priorities and make score-following a Term 2 functionality.
        * We ran into more merge conflicts with Unity files.
        * We realized that we were not going to finish score-following in time for Technigala. We are going to play a fixed-tempo recording in Unity to function as accompaniment. 
        * Syncing orchestra characters with instruments was fine, however when exported as .fbx and reimported, the instrument becomes detached from the parent bones, and the scaling of the instruments is extremely large.
    * **self assessment on progress**
        * We need to integrate the components of the project into a complete package.
        * We need to get a headstart on the score-following algorithm for next term.
        
        
          * week #9: 
              * Tie up all loose ends concerning any merge conflicts.
              * Put the project together.
              * Deliver a working application for Technigala on Friday.