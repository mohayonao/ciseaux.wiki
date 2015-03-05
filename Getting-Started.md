## Installation

```html
<script src="/path/to/ciseaux.js"></script>
```

## Create a Tape Instance

##### from url
```js
Ciseaux.from("/path/to/audiofile.wav", audioContext).then(function(tape) {
//                                      ^
//                                      |
//     this AudioContext is need in decodeAudioData
});
```

##### from ArrayBuffer
```js
Ciseaux.from(arraybuffer, audioContext).then(function(tape) {
});
```

##### from AudioBuffer
```js
Ciseaux.from(audioBuffer).then(function(tape) {
});
```
```js
// Synchronous API
tape = new Ciseaux.Tape(audioBuffer);
```

## Edit a Tape

see: [Editor's-CheatSheet](https://github.com/mohayonao/ciseaux/wiki/Editor's-CheatSheet)

## Render the tape to an AudioBuffer
```js
tape.render(audioContext).then(function(audioBuffer) {
  playWithYourApplication(audioBuffer);
});
```