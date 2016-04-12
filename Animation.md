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
Resizes objects bigger or larger, in EC this will be used to create objects on-screen, by having them scale up from nothing to full-size in their final position. 