## Installation

```html
<script src="/path/to/ciseaux.js"></script>
```

## Create a Tape Instance

```js
var audioContext = new AudioContext();

Ciseaux.context = audioContext;
```

##### from url
```js
Ciseaux.from("/path/to/audiofile.wav").then(function(tape) {
});
```

##### from ArrayBuffer
```js
fetch("/path/to/audiofile.wav").then(function(res) {
  return res.arrayBuffer();
}).then(Ciseaux.from).then(function(tape) {
  // edit tape
});
```

##### from AudioBuffer
```js
Ciseaux.from(audioBuffer).then(function(tape) {
});
```

## Edit a Tape

see: [Editor's-CheatSheet](https://github.com/mohayonao/ciseaux/wiki/Editor's-CheatSheet)

## Render the tape to an AudioBuffer
```js
tape.render().then(function(audioBuffer) {
  play(audioBuffer);
});
```