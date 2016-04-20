## Overview
This page details the specifications for design and implementation of animation in Emerging Citizens.

All animation will stem from one of four methods, listed here with its corresponding GSAP method/function.

[Link to GSAP documentation](http://greensock.com/docs/#/HTML5/GSAP/TweenMax/)

## Animation Methods

### Translation/Sliding
Slides the graphic along the X or Y axes. 

**TweenMax.to(obj, 1, {left:100})**  

                 ^   ^      ^
          Object  Speed  Var/value to change 

**TweenMax.from** and **TweenMax.fromTo** can also be used for translation, but are based on the object's origin rather than destination.

### Scale
Resizes objects bigger or larger, in EC this will be used to create objects on-screen, by having them scale up from nothing to full-size in their final position. This requires the CSSPlugin that accompanies TweenMax, and using the css object in TweenMax.to's Var/value parameter, in the form of css:{scaleX: , scaleY: }. Alternately, the AttrPlugin can be used to tween numeric attributes of DOM objects. 

### Bounce
All Translation/Scale effects should be accompanied by a Bounce effect at the end of the animation, where the animation extends beyond its final position for a few moments before snapping back to it. This is accessed from the Bounce. object, which is inserted in the Variable parameter in TweenMax.To. The Bounce.easeOut function is closest to the effect that we're looking for. 
`TweenMax.to("#scalerbox", 1, {scale:1.5, ease:Elastic.easeOut.config(.5,.1)});`

### Letter Scramble
Every time a room code is in a lobby, the different letters and numbers involved in the code will "scramble" in by quickly displaying other random letters and numbers before stopping on the final ones.

http://greensock.com/docs/#/HTML5/GSAP/Plugins/ScrambleTextPlugin/

### Bounce Text
This text will "bounce" letter by letter from left to right. While some letters are going up, the ones that have gone up will go back down. This will repeat for waiting text but only happen once to introduce text. When introducing text, it will also type itself in at the same time.

I imagine this would be a combination of typing text and bouncing text. But that might not be possible without splitting things up by character? Which might cost money??? I'm not entirely sure, this will have to be looked into more, and if it's not possible, find another method to replace it. Perhaps just regular typing things on.

http://greensock.com/SplitText

### Page Transitions
Requires more research, but attached are code snippets with different possible transition methods. GSAP can handle the actual animation/transitions, but then Ajax or HTML5's history.pushState would need to be used to access a different HTML page without reloading the URL.  

http://codepen.io/JoostKiens/pen/LExggp

### Character Typing/"Typewriter" Effect
When tweets (and possibly other text content) are presented to players, the actual body of the tweet will be revealed through an effect of the characters being typed in front of them. GSAP doesn't have an out-of-the-box function to achieve this effect, but refer to these two links for a script that accomplishes it.  

http://greensock.com/forums/topic/11361-typewriter-effect/
http://codepen.io/GreenSock/pen/QwmegN?editors=001

### Score Counter
When scores are displayed, have them count up to the score from 0. This will be done quickly but provides a cool effect. Fibbage adds steps where the text grows large and turns white as it counts to emphasize the counting, but I'm not sure if I want to copy Fibbage completely. It's a nice effect though.

### Draw On Effect
Things draw themselves onto the screen. For example, a checkmark would draw itself on like somebody was actually drawing a checkmark.

http://greensock.com/docs/#/HTML5/GSAP/Plugins/DrawSVGPlugin/

### Waiting Screens
When screens with text are waiting, if they end with ..., have the typewriter effect rewrite them over and over in a loop to signify waiting.

If it doesn't' have a ... at the end, perhaps have the text bounce effect happen every five seconds or so.

## Design Logic (Hashtag, You're It)

### Player Panels
Players in the game are represented by the names they enter, displayed on sliding panels (the only exception is when player votes are revealed at the end of the round), which are highlighted in the image below.  
![Highlighted Player Panels](https://i.imgur.com/95XVPsE.png)  
These panels should always be connected to a border of the screen, and first appear by sliding in from that side of the screen, and exit by sliding back towards its origin point. This establishes a visual persistence for the player, giving them the sense that their avatar never disappears from the game even if it has slid off-screen. When multiple panels are entering the screen, they should alternate sides of the screen they enter from so one side doesn't appear too 'heavy'.  

### Instruction Panels
Instructions to players in HTYI are presented in a very similar style as players--text is contained in panels will scale in, with the text later fading in as an opacity shift. Examples of these bars are highlighted in the image below.  
![Instruction Panes](https://i.imgur.com/uL6Fwjz.png)  

### Clock/Timekeeping Element  
When players are actively in the process of writing their fake hashtags, they can keep track of the time left by a centrally-composed clock, highlighted below.  
![Clock Element](https://i.imgur.com/hj6cb8m.png)  
The clock should be drawn on-screen by scaling up from its origin point such that it appears to grow out of nothing. This will appear in keeping with the rest of the animation design, but will be less visually-heavy/eye-catching as the more important instruction panels. With the more central composition of the clock, a slide-in would be too distracting and look awkward.

For ticking, the sound effect is ticking. Preferably the handle would tick with the sound effect so it might be difficult to sync up. If we can't sync them, then go with a smooth hand motion.

### Vote Options/Actual Votes
Because both vote options (shown below)  
![Vote Options](https://i.imgur.com/hUMsdr0.png)  
and actual player votes (shown below)  
![Actual Player Votes](https://i.imgur.com/AJqP861.png)  
are centrally-composed, they will scale-up from their origin point when they appear on-screen, similar to the clock. This will also help to visually distinguish the representations of actual players from the votes that they decided to make. 

### Tweets  
The tweet panel will incorporate two separate animation methods depending on the component of the tweet being displayed. First, the frame, including the profile picture, Name, Twitter Handle, and timestamp will scale in from its origin point like votes or the clock. After the frame is in place, the actual body text of the tweet (highlighted for example below) should display via the character-typing animation effect.  
![Tweets](https://i.imgur.com/nuYDE1Z.png)  
This will help to visually highlight the focal point of the tweet--the actual content--adding to the sense that real people created the tweet in front of the players, and emphasizes its timeliness.

### Real Hashtag Reveal

Instead of a blue highlight, perhaps the real hashtag on this screen is surrounded by animated lines that wiggle back and forth, kind of matching the style of the background. The effect would be similar to when children draw suns, but animated. On top of this, we could change the background color of the entire square to the highlight color. This transition would probably be a fade from white to whatever color it ends up being.

![](http://i.imgur.com/6KAjUwK.png)

### Final Scoreboard

The lines separating the scores should use the Draw On Effect if they survive the mockup redesign.

![](http://i.imgur.com/Myp89bf.png)

It could also be cool if the triangles on the top rotated in a circle, as if they were a spiky circle, but you can't see the rest of the circle because it's the same color as the board. So it's just the spikes moving.

![](http://i.imgur.com/UBClgjW.png)

## Design Logic (WikiGeeks)

### Typewriter Effect
Use this for description/context boxes/topics. Don't use this for things that are too long.

### Opacity
Have images fade in, kinda like how a polaroid camera would work.

### Drop-Down Effect
When WikiGeeks is showing the connections of the articles, have the articles drop down from underneath the previous ones. The lines connecting them will then draw themselves in using the Draw On Effect.

The topic and target article title will slide in from the right (the location they were in the previous screen).

Score, Time, and Clicks will scale in.

The first player row will fade in, and all following rows drop down from underneath in a cascading manner as if they are layered on top of each other.

The player and its number along with placeholders for score, time, and click will already be there. All placeholder text will be set to zero.

![](http://i.imgur.com/a73TJZo.png)

To display the correct score, time, and clicks, they'll count up from zero using the score counter effect.

## Design Logic (Wait, Wait, Don't MEME Me)

### Character Typing/"Typewriter" Effect (Mostly for WikiGeeks and Wait, Wait, Don't MEME Me)
When tweets (and possibly other text content) are presented to players, the actual body of the tweet will be revealed through an effect of the characters being typed in front of them. GSAP doesn't have an out-of-the-box function to achieve this effect, but refer to these two links for a script that accomplishes it.  

http://greensock.com/forums/topic/11361-typewriter-effect/
http://codepen.io/GreenSock/pen/QwmegN?editors=001

### Player Icons
Each player of WWDM will be randomly assigned a player icon by the system, which will appear by scaling up from its final position.  
![WWDMM Lobby](http://i.imgur.com/dEwgjD3.png)

### Instruction Elements
Panels that hold instructional elements will scale in, with the text fading in afterwards from an opacity shift. 

### Clock/Timekeeping Element  
When players are actively in the process of creating memes, they can keep track of the time left by a centrally-composed clock. The clock should be drawn on-screen by scaling up from its origin point such that it appears to grow out of nothing. This will appear in keeping with the rest of the animation design, but will be less visually-heavy/eye-catching as the more important instruction panels. With the more central composition of the clock, a slide-in would be too distracting and look awkward. 

### Character Typing/"Typewriter" Effect 
When text is presented to players, the actual body of the tweet will be revealed through an effect of the characters being typed in front of them. GSAP doesn't have an out-of-the-box function to achieve this effect, but refer to these two links for a script that accomplishes it.  

### Scoreboard
Score, Time, and Clicks will scale in.
The first player row will fade in, and all following rows drop down from underneath in a cascading manner as if they are layered on top of each other.
The player and its number along with placeholders for score, time, and click will already be there. All placeholder text will be set to zero.

http://greensock.com/forums/topic/11361-typewriter-effect/
http://codepen.io/GreenSock/pen/QwmegN?editors=001

## Extra Animations
There are certain animation effects that can be used depending on what the mockups end up looking like.

* One possible effect could be to introduce objects as desaturated and have them saturate over a short period of time. This will add an animation effect that is subtle and not too busy.

http://greensock.com/docs/#/HTML5/GSAP/Plugins/ColorPropsPlugin/

* If things have borders, they could possibly draw themselves on and around the things they are bordering, whether that's a square, rectangle, circle, etc. This might make things too busy but it's a possibility. It would probably appear after the object has popped up, as an accent animation.

* Since the mockup background has purple lines over it, perhaps there is a 2 or 3 frame animation of them wiggling? This might be too busy but a dynamic background could be cool.

*It would also be interested to either have the outlines of the people wiggle, or to go a step further and have them make different faces sometimes. I imagine this would be a random thing where it'd only be one player at a time and it would happen every other minute or so. This could add some fun to the characters without making it too distracting. The concept behind this is sort of like an idle animation, but since there is no idling in this game, it would just be alternating randomly between the players at random time intervals.