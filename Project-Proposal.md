# Ensemble Proposal
### James Lee, Bryan Shin, Marshall Peng, Ryan Hyun, Soohwan Park, Myles Holt | CS98 20W

![insert a team photo here]
https://drive.google.com/file/d/0BxcIydC0l6jBWVlabFFKTXNXd1BuRjQ2c0FmV3QycEk3N2Zv/view?usp=sharing

## Problem Statement
*What is the problem you are aiming to solve? This is not the solution, that goes later.*
* Most musicians never have the opportunity to perform with accompaniment in front of a full audience. As a result, during the rare chance that a musician gets to perform, his/her performance is often hindered due to stage-fright and lack of practice. 

## Stakeholders
*Briefly summarize who are all the stakeholders? These could be users, partners, admins, founders, etc.*
* Our stakeholders include beginner musicians who want to branch out in their practice, people who want to overcome stage fright, and music professionals who seek a more convenient means of practicing with a group.
* Potential partners include orchestras, music schools, and freelance music teachers who want to provide performance experiences to students/players
* Our team also holds a stake in this project in that we all share an interest in improving the quality of practice for all musicians and helping them overcome any feelings of anxiety with regard to performing for an audience.

## Proposed Solution
*Briefly describe your proposed solution.  How does it work and what does it do?*
* The solution allows a musician to practice with accompaniment and develop confidence when playing on stage. It provides the user with a VR experience that brings them to a setting populated by other musicians and an audience. The VR musicians follow along with the user's practice using machine learning models. This will help ease users out of stage fright with gradual exposure to settings with many audience members. It will also help musicians practice as if playing with an ensemble.

## Prior Work
*Briefly recap any particularly relevant sources from your state of the art research.*
* https://academic.oup.com/jmt/article/41/1/70/1035041 This case study demonstrated that VR therapy has some positive effect in addressing the symptoms of anxiety.
* https://arxiv.org/abs/1512.07748, this link describes algorithms for aligning a musicians current location in the music with a score on a computer. This is essential for creating real-time accompaniment.
* https://www.sciencedirect.com/science/article/pii/S1319157810800023, this link details methods of detecting the pitch in real time. This will be how our artificial accompaniment detects the location in the score that is being played.

## Impact
*Explain how a solution to this problem meets a real-world need. Does it have a broad potential impact?*
* Solving this problem helps people confront stage-fright. 
* It provides musicians with more opportunities to practice in a concert setting.
* Solving this problem can save many musicians the time and resources necessary to gather together for in-person ensemble practices.


## Success Metrics
*What are your ultimate success metrics? This could be changing one person's life for the better, or getting 1k downloads, or some performance threshold.* 
* Success looks like a product that faithfully recreates the environment of a performance setting with an audience and other musicians.
* If this project can help even one musician achieve a better practice environment or reduce stage fright, it is a success.

## Minimum Viable Product (MVP)
*Briefly describe your MVP features. Don't get bogged down in details, this should be a very terse list. What is the critical thing your product needs to do to be special? Build this from your User Personas.*
* Create a concert hall environment in VR.
* Provide fixed accompaniment for users' practice sessions.
* Surround the user with musician and audience member models.

## Validation 
*Explain how you plan to test/validate your product. Propose a term 1 and a term 2 validation idea. This can be different things depending on your project: user testing, or usage analytics, or performance characteristics. It can be done via surveys or in product analytics, or other performance measurements.*
* Term 1 Validation Strategy: Have the team run the application and evaluate the effectiveness of the implementations in providing a believable representation of a concert hall. We could evaluate the accompaniment accuracy using qualitative assessments. For performance analytics, we will measure the lag-time between when the musician plays and when the accompaniment plays. A lower lag-time is ideal.
* Term 2 Validation Strategy: Have users who are not on the development team evaluate the atmosphere conveyed by the concert hall environment and the accompaniment at a deeper level relative to term 1.

## Implementation Challenges
*What development challenges have you thought about so far?  Identify any risks and briefly discuss possible workarounds / alternatives.*
* The implementation of the tracking algorithm for the accompaniment to follow the player has proven difficult to understand. Instead, we could have the accompaniment play on a pre-rendered track with parameters to be set by the user. This is a contingency for 
* It may be difficult creating an environment that is realistic. This includes modeling a detailed concert hall and having a large audience of possibly thousands of people. This audience will also have to behave like a audience, with the members having different features, and random movements. This is one of the main features of the application, so having the environment be realistic is very important. One workaround that my help us is buying assets online.