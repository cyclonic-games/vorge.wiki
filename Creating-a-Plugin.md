```javascript
import Plugin from 'vorge/core/Plugin';

export default new Plugin('example', game => {
    game.subscribe('play').forEach(() => console.log("game is now being played"));
});
```