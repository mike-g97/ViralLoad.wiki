#Game Design

##Objective

</br>Keep your computer from getting infected from the virus invasion and get a high score. 

##Gameplay Mechanics
</br>The game uses some basic collision physics and tap to reach objective. As the virus collides to the physics body of the computer the computer becomes infected by a certain percentage. 
</br> The viruses spawn and switch between two modes, vulnerable and invulnerable depending on their color. The player will have to tap the virus when it’s vulnerable in order to delete it and keep it from reaching and infecting the computer. The player’s score is based on the number of viruses deleted.

##Level Design
In this game there’s only the main level. The level becomes more challenging as the player progresses through the level, the more viruses deleted ,the more viruses spawn.

##Technical

##Scenes

       •	Main Menu (needs play button and view high score button)

       •	Gameplay

       •	Game Over (needs current score, high score, play, and main menu)

       •	Pause (needs continue button, restart button, and main menu button)


##Controls/Input

       •	Swipe based controls

               o	Tap to delete viruses


##Classes/CCBs

       •	Scenes

               o	Main Menu

               o	Game Over

               o	Pause

               o	Gameplay

       •	Nodes/Sprites

               o	Entity (abstract superclass)

       •	Virus

               o	WorldObject (abstract superclass)

       •	Computer

##MVP Milestones

#### Week 1 (7/7 - 7/11/2014)

       •	Implement Gameplay scene and collision physics

               o	Add physics body to virus and computer

               o	Entity movement and spawning

       •	Viruses move all towards computer

       •	Implement tap to delete virus 

       •	Implement virus modes

               o	Choose colors for modes and sprite frame

       •	Implement virus moving animation

#### Week 2 (7/14 - 7/18/2014) - finishing a playable build

       •	Implement infected percentage and game over scene

               o	Add current score and high score

       •	Implement Main Menu 

               o	Add play button and view high score button

       •	Implement Pause and Game Over

               o	Add continue button, main menu button, and restart button

               o	Add current score, high score, play button, and main menu button
##### Week 3 (7/21 - 7/25/2014)

       •	Finish and polish 

       •	Level design -- playtest often!!

       •	Save user data -- how many viruses deleted

##### Week 4 (7/28 - 8/1/2014) - finishing core gameplay

       •	Refine level -- playtest even more often!!

##### Week 5 (8/4 - 8/8/2014)

       •	Determine what other polish is needed

##### Week 6 (8/11 - 8/15/2014) - finishing the polish

       •	Work on viruses deleted particle effects

       •	Integrate analytics

       •	Screenshots

       •	Write game description for App store

       •	Play around with Apportable to see if Android release is feasible
