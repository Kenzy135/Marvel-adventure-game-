# Marvel-adventure-game-<!DOCTYPE html><html>
<head>
  <meta charset="UTF- />
  <title>The Adventures of the Marvel Characters</title>
  <style>
    body { margin: 0; overflow: hidden; }
    canvas { display: block; }
  </style>
  <script src="https://cdn.jsdelivr.net/npm/phaser@3.60.0/dist/phaser.js"></script>
</head>
<body>
<script>
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  physics: {
    default: 'arcade',
    arcade: { gravity: { y: 500 }, debug: false }
  },
  scene: {
    preload: preload,
    create: create,
    update: update
  }
};let player; let cursors; let platforms; let music;

const game = new Phaser.Game(config);

function preload() { this.load.image('sky', 'https://labs.phaser.io/assets/skies/space3.png'); this.load.image('ground', 'https://labs.phaser.io/assets/platforms/platform.png'); this.load.spritesheet('hero', 'https://labs.phaser.io/assets/sprites/dude.png', { frameWidth: 32, frameHeight: 48 }); this.load.audio('afrobeat', 'https://cdn.pixabay.com/audio/2023/03/01/audio_6aa76e2969.mp3'); // Replace with real afrobeat track }

function create() { this.add.image(400, 300, 'sky');

music = this.sound.add('afrobeat'); music.setLoop(true); music.play();

platforms = this.physics.add.staticGroup(); platforms.create(400, 568, 'ground').setScale(2).refreshBody(); platforms.create(600, 400, 'ground'); platforms.create(50, 250, 'ground'); platforms.create(750, 220, 'ground');

player = this.physics.add.sprite(100, 450, 'hero'); player.setBounce(0.2); player.setCollideWorldBounds(true);

this.anims.create({ key: 'left', frames: this.anims.generateFrameNumbers('hero', { start: 0, end: 3 }), frameRate: 10, repeat: -1 });

this.anims.create({ key: 'turn', frames: [ { key: 'hero', frame: 4 } ], frameRate: 20 });

this.anims.create({ key: 'right', frames: this.anims.generateFrameNumbers('hero', { start: 5, end: 8 }), frameRate: 10, repeat: -1 });

this.physics.add.collider(player, platforms);

cursors = this.input.keyboard.createCursorKeys(); }

function update() { if (cursors.left.isDown) { player.setVelocityX(-160); player.anims.play('left', true); } else if (cursors.right.isDown) { player.setVelocityX(160); player.anims.play('right', true); } else { player.setVelocityX(0); player.anims.play('turn'); }

if (cursors.up.isDown && player.body.touching.down) { player.setVelocityY(-330); } } </script>

</body>
</html>
