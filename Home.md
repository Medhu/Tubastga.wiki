Welcome to the Tubastga wiki!

2021.11.23: Added the development branch to the git remote. Working on several different things. 1) Control of pieces is changed a bit 2) working on an Editor to be able to draw maps.

2017.01.14: I'm have been working on the GUI of the game. I have started to use the graphical resources in www.wesnoth.org - I posted a question in their forum - but it seems that this project allows other projects to user their graphics (through the conditions of GPL). I have achieved that the map now uses Wesnoth graphics. I am currently working on adjusting the "select piece" and "select patch" solutions. It is taking a bit of time for me because this is done between so many other things. When this is done the game should be a lot more appealing. I do not now when this will be committed too GitHub.

2016.10.20: I have now committed the new version of the engine and the demo game.

2016.09.25: There is still activity on this project:) There is a lot of progress on issue of making the engine able to receive commands from several players at the same time. The engine is now able to move several pieces at the same time.
Of course the re-work was much bigger than I though:) The changes has been considerable throughout the engine, the Server API, the Remote Server API, the Lua interface the tests and the example game. The Client and GUI of course needed changes. The Client GUI logic was not a pretty part of the code, so during this re-work I have put some more love in the GUI-logic, in order to make it a bit simpler to find your way through it.

The game-content has not had any progress. I have a small idea to ask the Wesnoth project if I am allowed to use their graphics. I have seen posts in their forums that this might be possible if you are open source and not earning money etc.

I have moved from Subversion on my work - even if no-one asked for it :)  just found that the re-work mentioned did change the file names, folder structure and so on. Trying to work in Subversion, and then in the last minute put this into Git would be messy.

The new variant is not available in GitHub yet. I hope to release a version during the autumn.


2016.07.08: I am slowly re-working the engine/game. 
During the development I found that the gameplay in the current variant feels very slow. The turn-by-turn gameplay and the fact that the player have to move the piece one by one feels very dull. Even if I at the start actually had a game of the type "civilization" or "colonization" in mind - apparently after really trying this on my own game, that did not feel like an enjoyable game experience. The variant I am working on now, makes it possible for the game to receive commands to pieces at the same time from several players. The game will be able to execute several commands at the same time.

The other issue, is the game-content. When I started this project, I did not realise how hard it would be for me to create a world and story. I am not an author, graphical artist or musician. What I find, is that I have enjoyed programming the technical things in this game - but now to try to really create any game world is very hard.

For the time being all development is existing on my pc :) and in my own Subversion archive so not a lot of changes will appear in GitHub. Only if there is any kind of interest from someone I would consider to move fully to GitHub.