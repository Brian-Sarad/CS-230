# CS-230
Client and software requirements

The Gaming Room wanted to make Draw It or Lose It available to more people. The game was originally only available on Android, so I designed a version that people could play in a browser on a phone, tablet, or computer. The game needed to support multiple games, teams, and players. Each one needed its own ID, and the service needed to check whether a name was already in use before creating a new game, team, or player.

What I did well

I think I did a good job explaining why I made certain decisions. For example, I put the timer and scores on the server so everyone in the same game would see the same information. If someone switches apps on their phone and then comes back, the browser can ask the server how much time is left in the round.

How the design document helped me code

The domain model helped me see how Game, Team, and Player fit together before I started coding. Seeing those classes together made it easier to decide where to put things they all needed, like names and IDs. It also helped me see why GameService should check whether a game name is already taken before creating a new game.

What I would revise

I would add a diagram for what happens if a player sends a guess and loses their connection before they see the result. I mentioned reconnecting in the document, but I would show what the player sees when they return and how the server checks whether it already counted the guess.

How I considered the users’ needs

I thought about what it would be like to play the game on a phone or with a slow connection. On a phone, the timer needs to be easy to read, and the controls need to fit on a smaller screen. I also suggested loading the drawing before the round starts so players with slower connections have more time to load it. Those details matter because the game is timed, and waiting for a drawing to load can cut into the time someone has to guess.

How I would approach a similar project

I started with what The Gaming Room wanted the game to do and used the domain model to figure out how the main parts would work together. Next time, I would turn the requirements into a short list of things I can test. For example, if the game needs to work across devices, I would have one person join from a phone and another join from a computer. Then I would check that they can play in the same round and see the same timer and score.
