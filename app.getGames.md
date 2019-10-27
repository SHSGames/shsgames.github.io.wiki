`app.getGames()`:

Returns a promise that will resolve to an array of [`Game`](Game-instance) instances.

```javascript
app.getGames().then(games => {
    console.log(games)
});
```
