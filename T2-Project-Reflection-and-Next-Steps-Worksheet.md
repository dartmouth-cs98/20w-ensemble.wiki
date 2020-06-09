## T2 Project Reflection and Next Steps Worksheet

## Original idea
*Revisit your original goals (check out your project proposal).*
* Create a concert hall environment in VR.
* Provide a real-time accompaniment soundtrack that follows the tempo and the position in the music of the soloist
* Surround the user with musician and audience member models.


#### MVP Progress? 
*What progress did you make towards your original MVP / on your stretch goals?*
* We had a workable stage.
* We designed and sculpted orchestra and audience models.
* We implemented raycasting and touch UI for navigating the program.
* In general, we created a rough, semi-realistic concert experience.
* We narrowed down possible implementations / papers that we might follow when implementing score follwing.

#### How is it different?
*How is your project different from what you envisioned?*
* The concert hall, though acceptable, did not fully mimic a realistic concert hall
* The character models (audience and orchestra members) were not super realistic.
* The accompaniment soundtrack was a fixed soundtrack.
* The user interaction with the scene was not as intuitive and seamless as we had hoped.


#### Still happy with direction?
*Most importantly, are you still happy with the direction that your project is headed?*
* Yes, we can stick to this current direction until we are nearly done with the core functionalities because all the other directions diverge off of them.
* In other words, we do have room for pivoting if we need to.
* Also, it will be easy to add more features on to our core application.


#### What do you wish went differently?
*What do you wish had gone differently / are there features you wish you hadn't made or made differently?*
* If there were no merge conflicts, it would free up our time and energy.
* We could have stuck with a single model for score following instead of trying multiple approaches, and ultimately coming back to one of the first models we considered.


## Feedback
*What feedback from last term do you think is relevant and interesting to incorporate. List your feedback broadly and label them with how they stack up for your vision. These may already be in ZenHub but after this discussion they should be.*
* [critical 🔥]: We need to create at least a usable version of the score following.
* [critical 🔥]: Some of the interactions with the virtual environment were unintuitive and difficult to understand (i.e. touching objects).
* [critical 🔥]: Add an introductory tutorial scene to help with this.
* [critical 🔥]: Have consistent UI throughout the program. For example, we could implement "pinching" for all of UI instead of "touching".
* [critical 🔥]: Character models could be changed.
* [stretch goal 🍦]: Make the characters more friendly-looking.
* [stretch goal 🍦]: Add more diversity of characters.
* [stretch goal 🍦]: Implement multiplayer functionality.


#### Questions
*Think about where the project is headed. What are some questions that you/users/me have about direction/features/functionality that could use some validation?*
* Is the score following algorithm, as it's currently planned, a viable option or do we need to do something more simple?
* Can a user with no experience with VR successfully navigate the application?
* How much weight should be geared towards graphical elements as opposed to functionality (if we want to create an application where the goal is to relieve stage fright, it may be a better idea to put more effort into graphical elements .


#### Answers
*Think of ways that you might validate these: discussion with your team, advice from me, polling the class, asking users, and/or collecting and analyzing usage data. Write down some ideas here. This isn't how to validate your project as a whole, but about specific feedback/features.*
* Quickly reach a prototype that's testable so that we can verify the idea.
* Ask various musicians to play pieces with the accompaniment algorithm to see if it works well.
* Ask various musicians, as well as non-musicians, to play through the application from start to finish, to see if all the scenes and steps make sense and have no bugs.



## Vision
*Refine your vision.*

#### Feedback Analysis
*How does the current feedback/user testing/progress change how you think about the direction of the project?*
* We need to make the program more intuitive to use.
* We should try to refine the models and animations to be more realistic: jittery movement and awkward positioning take away from the authenticity of the experience.
* We need a bigger stage and louder audio sources.


#### Pivot/Adjustment
*If you were to consider a pivot or adjustment in what the product is, what would it be?*
* Mesmerizing visuals could accompany the music depending on the content of music.
* We could implement hand gestures linked to solfege that provides foundational musical education to whoever wants to learn the basics of music theory.
* Add in the ability to play as a part of a small ensemble, such as as duet or quartet.


#### Ideal Goal
*In an ideal world if you could build out your project to be anything without any constraints of time or skill what would you want to do? Dream big — you can do more than you think. Try to push the limits. This does **not** commit you to anything, so don't worry about overpromising, this is to get you dream about where you **really** want your project to go without constraints. Please don't skimp on this part.*
* The product would be as polished as possible. 
* We would have a photo-realistic stage and extremely high-quality models, with accurate animations of orchestral and audience movements.
* There would be a complete accompaniment that plays and follows the soloist in real time.
* The application would have a large database of pieces to select from.

#### Mission Statement
*Now write a mission statement for your project as you see it after all of this great brain activity. Just a few sentences suffices.*
* We aim to deliver a product that provides a faithful representation of an orchestral performance. 
* Our product should help beginner musicians overcome stage fright and offer a novel practice method to intermediate and advanced musicians.
* The virtual accompaniment should mostly be inobstructive to the user's playing and be an enhancement of the practice session rather than a hindrance.



## How to get there
*Now that you've thought about where your project is headed and where you want it to go write down how might approach getting there.*

#### What are your concrete next steps?
* To save time, rather than rebuilding it every time you edit something in the scene, implement real-time editing, viewing in the oculus.
* Write up a tutorial section of the program to help guide the user in using it.
    * Devise a ministage, or a scene where user can play around with his "hands."
* Implement score following algorithm.
* Animate the orchestra members (in sync with the music?) as well as the audience members.
    * Audience should clap at the end of the song.
    * Orchestra members should swing, playing their instruments with the rhythm.
* Link Hand gesture detection with some of the functionalities.
    * e.g: "fist up" for "pause music"

#### What are some blockers in your way? 
* The score following implementation is still in pre-testing.
* Many of the papers on score following are difficult to understand. It is also difficult to create a working prototype based on the theory of the papers.
* Merge Conflicts --> Create miniscenes (toy scenes) that will later be merged into one big scene.


## TeamWork 
*lastly, at the end of last term in the term summary you did a bit of work around teamwork. this is just a reminder for everyone to revisit that and if you have any new or further thoughts after the break feel free to record them here.*
* With most of the commitments on campus gone, meetings may become more regular. Zoom meetings are already shown to be very effective. 
* We will also split up each of our scenes into two or more based such that more than one person can work on a scene at the same time while avoiding merge conflicts.
