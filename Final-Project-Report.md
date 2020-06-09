# Final Project Report

## Summary/Debrief 
As musicians, it was natural for us to come up with the idea of building a virtual environment for other musicians who have stagefright or who need more practice on stage. Hence, coming up with the idea and the different functionalities was definitely easy, as it was our area. It was also easy for us to divide up the tasks as we had designers and those who focus more on the backend and the algorithms. 

Overall, we were able to accomplish nearly all of the milestones for this project. The user is able to select a piece and perform in a realistic auditorium, with a customizable number of audience members watching. There are various other settings to adjust, such as tempo, auditorium size.

Additionally, the implementation of the cutting-edge score following algorithm certainly took a while. It required reading numerous academic papers, trying out many different methods, and choosing the one that behaves well with Unity. This last point was very difficult to accomplish. Though the algorithm itself works well, we found that the communication between the Python server (which handles all of the score following) and the Unity client actually has a bit of a time delay. This means that between when a note is registered by the Python server to when the Unity client plays the orchestral accompaniment, there is a half-second delay. Though this sounds arbitrary, it actually makes playing alongside the score-following accompaniment nearly impossible.

## Validation 
For our project, validation was very qualitative. It revolved around a subjective opinion on what the user flow was like. Importantly, our team had various musicians who were able to test and determine if this product was of actual musical value. However, there were no discrete and quantitative metrics to measure the success of our project, especially since the purpose of EnsembleVR is to evoke certain emotions in the users, which cannot be quantified. 


## Potential Next Steps
Overall, the project checks off all of the main components we were striving towards. However, there are many refinements we could make going forwards. We would like to continue this project by incorporating more songs into our projects, specifically designed for specific instruments. There could, of course, be more models, more orchestra members, more instruments, as well as more refined animations for each of these. Of course, we are limited by the computational power of the Oculus Quest, so filling an entire auditorium with audience members essentially crashed the game.

We also want to figure out a more efficient way of computing the score-following, such that the information can be sent to the headset much quicker. If this delay could be reduced to even just under 0.1 seconds, this would absolutely be viable and reasonably playable.

## Final Takeaways
This was a great project to undertake, and we all learned tremendous amounts about developing a product from inception to deployment. We all learned unique skills, whether it was how to code in C# and Unity, or how to model in Maya. 

We also learned many lessons about Git workflow (through countless merge conflicts and mistakes). Know your tools beforehand. Having a .gitignore file wasn't enough. Having a predefined workflow with Unity and Git is essential, as is communicating between team members to ensure that the same scene isn't being worked on in two different branches. Scene merge conflicts were especially painful, since the source code for these scenes was not readable.

We all gained so much satisfaction in seeing a project, which just two terms ago, was just a thought in our head, turn into a fully deployable virtual reality game. Additionally, we realized just how versatile and powerful virtual reality was!