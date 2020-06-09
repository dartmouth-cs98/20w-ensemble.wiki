* Retrospective on Sprint #1: 
    * members in attendance:
        selfie proof of meeting (https://gyazo.com/702ea5507106a1e7c11f194635460c4a)
        - [x] Ryan Hyun
        - [x] Bryan Shin
        - [x] Soohwan Park
        - [x] Myles Holt
        - [x] James Lee

    * what worked well
        * We figured out how to properly split scenes in order to work concurrently on functions that will be in the same scene in the final product.
        * We also figured out how to merge the proper scenes at the end of each week which would serve as checkpoints
        * We've made definite progress on the score following algorithm.
        * We have implemented the possible output funcitions for the score following algorithm: individual note playback and wav file tempo adjustment.
    * what didn't
        * By the time of our meeting, we hadn't tested the load additively function, so we were still 100% not sure about the separate-scene approach.
        * We've looked into tempo/beat tracking. However, the implementation is still unclear for this similar to score following. Thankfully, progress is definitely being made.
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * We are making good progress, and most importantly, we are setting ourselves up for faster progress in the future by improving the structure and implementaiton of our project. 
          * We have a good idea of how to work on Unity more efficiently (without merge conflicts), so we should have less trouble with version control this term.
          * We still need to refine the models and get smooth UI and scene transitions.
        * lay out *each* of the following weeks till end of term with brief goals for each
          * current week: 
              * Establish good Unity-git conduct with the separate-scenes approach.
              * Make strong progress on refining animations.
              * Figure out communications between oculus and external source (computer, server, etc)
          * week 3: 
              * Nearly finish refining models and animations
              * Sync music, animations, and user-flow together
          * week 4: 
              * Test score-following and try to integrate the algorithm with Unity.
          * week 5:
              * Finalize all animations 
              * Finalize character models
          * week 6:
              * Work through all edge cases for the application, and ensure seamless transitions from start to finish of the game.
          * week 7: 
              * Finalize the application based off of user-testing within our own team members
          * week 8: 
              * Conduct user testing with other peers to find even more edge cases and suggestions
          * week 9:
              * Finish integrating the suggestions from user-testing
          * week 10:
              * Finalize the application!


* Retrospective on Sprint #2: 
    * members in attendance:
        selfie proof of meeting (https://files.slack.com/files-pri/TQ19QMD6Z-F011Y5URH3N/screen_shot_2020-04-13_at_12.58.40_pm.png)
        - [x] Ryan Hyun
        - [x] Bryan Shin
        - [x] Marshall Peng
        - [x] Myles Holt
        - [x] James Lee

    * what worked well
        * The basic tempo tracking works with tap inputs. It gives a bpm value after each note played. The next step is to translate this bpm to a soundtrack speed multiplier, and then test to see if the experience is reasonable.
        * We have a thorough tutorial mode that should help users understand how to interact with the product. 
        * We have not had sticking points with respect to modeling and animations so far.
        * We were able to create clapping animation based on whether song had ended or not
    * what didn't
        * We haven't finished a working implementation of score-following.
        * We haven't yet figured out how to communicate between the oculus and a computer. This will be this upcoming week's task.
        * We need to pick up the pace in order to finish a serviceable product by week 7.
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * We are making good progress on refining various elements of our project. The dynamic music accompaniment algorithms have become tangible, testable, python scripts that just need to be refined and tuned. We are in the process of further refining the unity elements such as models, animations, and interactions.
        * lay out *each* of the following weeks till end of term with brief goals for each
            * current week:
                * Nearly finish refining models and animations
                * Sync music, animations, and user-flow together
                * Figure out communications between oculus and external source (computer, server, etc)
            * week 4:
                * test score-following and try to integrate the algorithm with Unity.
            * week 5:
                * Finalize all animations
                * Finalize character models
            * week 6:
                * Work through all edge cases for the application, and ensure seamless transitions from start to finish of the game.
            * week 7:
                * Finalize the application based off of user-testing within our own team members
            * week 8:
                * Conduct user testing with other peers to find even more edge cases and suggestions
            * week 9:
                * Finish integrating the suggestions from user-testing
            * week 10:
                * Finalize the application!

* Retrospective on Sprint #3: 
    * members in attendance:
        selfie proof of meeting (https://dartmouth.enterprise.slack.com/files/W0101JTG3G9/F01272B1YQJ/screen_shot_2020-04-20_at_6.20.26_pm.png)
        - [x] Ryan Hyun
        - [x] Bryan Shin
        - [x] Marshall Peng
        - [x] Myles Holt
        - [x] James Lee
        - [x] Soohwan Park

    * what worked well
        * Tempo following (speeding up/slowing down) works pretty nicely.
        * Animations of orchestra members have been standardized and implemented.
        * Animation of auience have been fixed so that it is not as jittery and excessive. 
    * what didn't
        * For score following, might need to rework representation of Score and Notes.
        * We had trouble scheduling a meeting outside of class last week. 
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * We have the technical portion of the project finished. We need to integrate that into the rest of the program. We also need to clean up our repository. Once we finish these steps, we should have a serviceable product.
        * lay out *each* of the following weeks till end of term with brief goals for each
            * current week:
                * Figure out communications between oculus and external source (computer, server, etc)
                * test score-following and try to integrate the algorithm with Unity.
                * Clean up repo.
            * week 5:
                * Finalize all animations
                * Finalize character models
            * week 6:
                * Work through all edge cases for the application, and ensure seamless transitions from start to finish of the game.
            * week 7:
                * Finalize the application based off of user-testing within our own team members
            * week 8:
                * Conduct user testing with other peers to find even more edge cases and suggestions
            * week 9:
                * Finish integrating the suggestions from user-testing
            * week 10:
                * Finalize the application!


* Retrospective on Sprint #4: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F012N0V1LE7-a428f977d9)
        - [x] Ryan Hyun
        - [x] Bryan Shin
        - [x] Marshall Peng
        - [x] Myles Holt

    * what worked well
        * The efficiency of the score following algorithm was improved greatly, reducing the runtime to be faster than the rate at which we record.
        * The animations for the orchestra are made and synced up with the music start/stop
        * We have a working game manager script that keeps persistent changes across scenes.
        * Added designs and new changes to frontstage to give a more realistic look
    * what didn't
        * Frame rate of when looking at the orchestra is quite low. We have to improve framerate
        * We had some trouble with setting up a meeting during class this week.
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * The Unity client is looking good, nearly all of essential functionality is there.
          * We have overcome most of the setbacks we've run into with the score-following algorithm.
          * We still have to wire the settings to the rest of the project.
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * current week:
                * Finalize all animations
                * Finalize character models
                * Incorporate the dynamic score following into the Unity application
                * Figure out communications between oculus and external source (computer, server, etc)
            * week 6:
                * test score-following and try to integrate the algorithm with Unity.
                * Work through all edge cases for the application, and ensure seamless transitions from start to finish of the game.
            * week 7:
                * Finalize the application based off of user-testing within our own team members
            * week 8:
                * Conduct user testing with other peers to find even more edge cases and suggestions
            * week 9:
                * Finish integrating the suggestions from user-testing
            * week 10:
                * Finalize the application!

* Retrospective on Sprint #5: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F012N0V1LE7-a428f977d9)
        - [x] Ryan Hyun
        - [x] Bryan Shin
        - [x] Marshall Peng

    * what worked well
        * There were no significant merge conflicts that interrupted workflow. 
        * The project has improved visually, specifically the back and front stages.
        * Alot of the individual components are being finished and refined nicely. Now we have to connect all of the parts together.
        * The score-following works reasonably with simple pieces and melodies. We are working on a simple demo.
    * what didn't
        * The frame rate when looking at certain parts of the scene is really bad due to the models and animations
        * Our Unity project is getting messy in terms of organization, both the Github repository and the Unity files proper
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * Our project can navigate each scene smoothly. We need to incorporate the finished score-following algorithm into the Unity side. We also have to continue polishing and streamlining models and animations. Finally, we need to implement smaller features into the front stage and back stage such as music selection and set tempo playback.
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * current week:
                * Finalize all animations
                * Create simpler models to improve frame rate
                * Establish two-way TCP connection between Unity project and python application
                * Work through all edge cases for the application, and ensure seamless transitions from start to finish of the game
                * Clean up our repository; remove uneeded files
            * week 7:
                * Finalize the application based off of user-testing within our own team members and the other VR team
            * week 8:
                * Conduct user testing with other peers to find even more edge cases and suggestions
            * week 9:
                * Finish integrating the suggestions from user-testing
            * week 10:
                * Finalize the application!

* Retrospective on Sprint #6: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F013E42V353-fdb82627b1)
        - [x] Ryan Hyun
        - [x] Bryan Shin

    * what worked well
        * All of the individual components are essentially finished. Similarly, these componenets have been wired together.
    * what didn't
        * We did not get to work on writing any of the server/client components of the project.
        * We had a minor merge conflict at the beginning of the week that stalled progress, but we were able to fix it for the most part.
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * All aspects of the project outside of the connection between the Unity application and the python application are finished. We only need to complete the C# server and python client. We also need to work on lighting in the scenes and continue improving models and animations.
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * week 7:
                * Finalize the application based off of user-testing within our own team members and the other VR team
                * Optimize application to run with highest possible framerate
                * Wire the python and the Unity applications together
                * Clean up repository structure
            * week 8:
                * Address any suggestions or concerns brought up during dog-fooding
            * week 9:
                * Finish integrating the suggestions from user-testing
            * week 10:
                * Finalize the application!

* Retrospective on Sprint #7: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F013E42V353-fdb82627b1)
        - [x] Ryan Hyun
        - [x] James Lee

    * what worked well
        * Putting the project together scene-by-scene was fairly painless and easy.
        * Fixed audience member bugs that cause slow animation loading.
        * Improved frame rate and performance by randomly causing no movement in some of the parameters
    * what didn't
        * We reached a point where progress was limited by the amount of merge conflicts we encountered this week.
        * We have to redo changes to the audience members to fix merge conflict.
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          * We have a working apk with most of the desired functionality. We need to add lighting and other small details. We also need to make sure the score-following runs smoothly on the Oculus. 
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * week 8:
                * Fix minor bugs and polish scene design
                * Test the score-following algorithm in Unity
                * Address any suggestions or concerns brought up during dog-fooding
                * Finalize what parameters are best for the audience member movement for performance.
            * week 9:
                * Finish integrating the suggestions from user-testing
                * Clean up repository structure
                * Finish the functionality to render small/medium/large audience hall, and generate the audience randomly.
            * week 10:
                * Finalize the application!

* Retrospective on Sprint #8: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F013E42V353-fdb82627b1)
        - [x] Ryan Hyun
        - [x] James Lee
        - [x] Soohwan Park

    * what worked well
        * We have established a working connection between the python application and the Unity project.
        * We have an organized structure for sending JSON messages between the Unity project and python app
        * We have finished the animations and layout of the audience
    * what didn't
        * The python app actually sends messages a little too fast for Unity to handle. We have a queue with a capacity of one message to address this.
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          *  We have the full functionality of our product implemented. We only have to work out some bugs in the more technical portion of the project. We also need to address minor UI concerns and visual appeal. This should be manageable for the time we have remaining.
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * week 9:
                * Refine UI, design for Backstage and Settings
                * Test appilication for frame rate issues and adjust the audience settings accordingly
                * Smooth out the connection for score-following
                * Finish the functionality to render small/medium/large audience hall, and generate the audience randomly.
            * week 10:
                * Finalize the application!
                * Clean up repository structure
* Retrospective on Sprint #9: 
    * members in attendance:
        selfie proof of meeting (https://slack-files.com/TQ19QMD6Z-F013E42V353-fdb82627b1)
        - [x] Ryan Hyun
        - [x] James Lee
        - [x] Bryan Shin
        - [x] Marshall Peng
        - [x] Soohwan Park

    * what worked well
        * We have implemented all major functionalities planned for this project. 
        * We finally fixed some bugs that have been present for weeks.
        * We added a short demo piece to demonstrate things like audience and orchestra actions, and general user flow.
        * layed out the full audience, now we only need to adjust animation parameters for frame rate optimization.
    * what didn't
        * We still need to test the limits of the Quest to determine the scale of some settings such as audience size.
        
    * self assessment on progress
        * where are you in relation to progress towards final product? 
          *  We have to polish the project visually. We also have some minor UI fixes to implement.
          *  We have to decide whether to add some of our stretch features, such as changing audience and hall settings from user preference.
        
        * lay out *each* of the following weeks till end of term with brief goals for each 
            * week 10:
                * Test application for frame rate issues and adjust the audience settings accordingly
                * Finalize the application!
                * Clean up repository structure, including removing unneeded files
                * Create a score-following demonstration video to display during technigala