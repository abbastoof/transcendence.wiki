What kind of data do you need to save and handle when running a game of pong?

- location of paddles
- direction of the paddles (for nice to have things)
- velocity of the paddles (for nice to have things)
- location of the ball
- direction of the ball
- velocity of the ball
- points
- start time
- end time
- current game time
-> save that to total duration when game ends
- current rally time
- longest rally
- shortest rally

Nice to have stuff:
- IDEA: when someone scores a point, save last 10 seconds of gameplay for replay use?

Other notes:
- inmemorysqlite db for running games, then saving game info eventually to the postrsql db (maybe, depends on the tech we use for server side game)