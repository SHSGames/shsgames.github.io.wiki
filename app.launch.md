`app.launch(GameInstance game[, Redirectable redirect])`

Launches the specified [`GameInstance`](Game-instance).

It is recommended that what ever user interaction that launched the game be a [`Redirectable`](Redirectable). In this case you would pass `this` in for `redirect`.