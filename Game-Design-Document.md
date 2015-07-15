# Meditation Waterfall "Takigyo"
## Game Design
### Objective
Short:
You are under a waterfall and tap the screen just before you are hit by the rock fallen from above.

Long:
Mission of this game is to keep on meditated under a waterfall as long as you have Hit Point (Meditation Gauge).
Touch any where in the screen to HARDEN your character just before you are hit by the boulders fallen from above.
Harden only works while the screen is touched. Beware, Harden consumes HP.

![](https://spiritualjapan.files.wordpress.com/2013/05/kouryu1.jpg)
> Takigyo, also called waterfall meditation, consists of standing underneath a waterfall - often strongly rapid - for a prolonged period of time wearing a uniform that is traditional to Buddhism. The purpose of "Takigyo" isn't to feel pleasure in the pain of the surging water, of course, but to clear your mind of all thought - a core teaching in Buddhism.)

### Gameplay Mechanics
Touch the screen to use "Special Power" that makes you body hard enough to destroy the obstacle from above.

![錬](http://i.gyazo.com/0345073a51befe015b993251ff9e8392.gif)

You cannot keep on touching the screen because the power uses meditation gauge and when it gets zero you'll be kicked out of the waterfall.
Now your goal is to tap as short as possible when obstacle is just above you.
When you got hit by the obstacles, your meditation gauge will decrease much faster than you are using the power and get fainted for a second.

It's a turn based game. Each turn 3 to 6 rocks will be fallen from above rhythmically.
As long as you survive, it gets more harder to survive.
Listen to the sound of the evil guy drops obstacles into the river above your waterfall.
Tap the screen just as same timing as the sound you just heard.

The will also be a multiplayer game.

![](http://www.info-toyama.com/doc/loculture/vol14/images/index/takigyo_img01.jpg)

### Level Design
There will be recovery item between the rock and you can't get them while you are using your power.

## Technical
### Scenes
* Lobby
* Single Player Game Scene
* Multiplayer Lobby
* Multiplayer Game Scene

### Controls/Input
* Tap based controls
  * Tap and Hold to Harden your character.

### Classes/CCBs
* Scenes
  * Lobby
  * Gameplay
  * Multiple Gameplay
* Nodes/Sprites
  * Lobby Button and Background
  * 

## MVP Milestones
### Week 1 (7/13 - 7/17/2015)
* Implement title and gamescene
* Build simple GamePlay Stage
* Tap the screen to use harden power
* Collision Check from fallen obstacle above

### Week 2 (7/20 - 7/24/2015) - _finishing a playable build_
* Make rhythmical patten for the obstacles
* GameCenter - Add High Scores
* Add sound effects and BGM

### Week 3 (7/27 - 7/31/2015)
* Prepare the lobby to matching
* Sync up to 4 people
* Make Multiplay GameScene

### Week 4 (8/3 - 8/7/2015) - _finishing core gameplay_
* Blush up images and animations
* Add characters if possible
* Improve network issues

### Week 5 (8/10 - 8/14/2015)
* Continue to refine animations, assets, and game balance
* Integrate analytics
* Screenshots
* Write game description for App store

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Adjust the game balance
* Determine what other polish is needed