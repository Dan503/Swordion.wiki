`````````````SASS
@include M-kf-animate($name, $keyframes, $timing: 1s, $loops: infinite, $ease: linear, $fill: both);
```````````````````````

##In this section

* [[Basic Usage|https://github.com/Dan503/Swordion/wiki/Keyframe-animations#basic-usage]]
* [[Auto generated keyframes|https://github.com/Dan503/Swordion/wiki/Keyframe-animations#auto-generated-keyframes]]
* [[Animation settings|https://github.com/Dan503/Swordion/wiki/Keyframe-animations#animation-settings]]
* [[Predefined keyframe animations|https://github.com/Dan503/Swordion/wiki/Keyframe-animations#predefined-keyframe-animations]]

##Basic Usage

The easiest way to use CSS keyframe animations is with the kf-animate mixin. Here is an example of how to do a simple animation of something fading in and out continuously (also the text is changing color).

`````````````SASS
//A simple SASS keyframe animation

.element {
	$fadeInOut:
		0% (opacity: 0, color: red),
		80% (opacity: 1, color: blue),
		100% (opacity: 0, color: red),
	;
	@include M-kf-animate(fadeInOut, $fadeInOut);
}
```````````````````````
```````````````````````CSS
/*CSS output*/
@-webkit-keyframes fadeInOut {
	0% { opacity: 0; color: red; }
	80% { opacity: 1; color: blue; }
	100% { opacity: 0; color: red; }
}
@keyframes fadeInOut {
	0% { opacity: 0; color: red; }
	80% { opacity: 1; color: blue; }
	100% { opacity: 0; color: red; }
}
.element {
	-webkit-animation: fadeInOut 1s infinite linear both;
	animation: fadeInOut 1s infinite linear both;
}
```````````````````````

##Auto generated keyframes

It can get really tedious having to figure out what all the keyframe percentages need to be, especially if you just want them all to be evenly spaced and there's like 8 of them or something.

Well guess what! Swordion is able to take away all that pain and figure out the key frames for you! As long as you are happy with the keyframes all being evenly spaced, this is a perfectly fine way of writting your SASS animation code:

`````````````SASS
//Let Swordion calculate the keyframes for you!

.element {
	$fadeInOut:
		(opacity: 0, color: red),
		(opacity: 1, color: blue),
		(opacity: 0, color: red),
	;
	@include M-kf-animate(fadeInOut, $fadeInOut);
}
```````````````````````
```````````````````````CSS
/*CSS output*/
@-webkit-keyframes fadeInOut {
	0% { opacity: 0; color: red; }
	50% { opacity: 1; color: blue; }
	100% { opacity: 0; color: red; }
}
@keyframes fadeInOut {
	0% { opacity: 0; color: red; }
	50% { opacity: 1; color: blue; }
	100% { opacity: 0; color: red; }
}
.element {
	-webkit-animation: fadeInOut 1s infinite linear both;
	animation: fadeInOut 1s infinite linear both;
}
```````````````````````

##Animation settings

If you want to maybe have a slow fade in while the background changes colors, you can do this:

`````````````SASS
//only animate the attributes you want to

.element {
	$fadeInOut:
		(background: red, opacity: 0),
		(background: blue),
		(background: green),
		(background: yellow),
		(background: orange),
		(background: grey),
		(background: black),
		(background: white, opacity: 1),
	;
	@include M-kf-animate(fadeInOut, $fadeInOut, 1s, 1);
}
```````````````````````

If you are wondering what that `1` at the end is, it's the number of loops the animation will play for. Most of the time you will want this to be either `1` or `infinite`, it defaults to infinite.

This is the order that the kf-animate attributes go in and their default settings:

`````````````SASS
@include M-kf-animate($name, $keyframes, $timing: 1s, $loops: infinite, $ease: linear, $fill: both)
```````````````````````

`$timing` is used for both duration and delay. Duration is always the first value and if you add a second value to the `$timing` variable it will be the delay.

If you are wondering what the `$fill` variable is, it's the `animation-fill-mode` property. If you're still confused, have a read of this excellent article: <a href="http://www.sitepoint.com/understanding-css-animation-fill-mode-property/" title="">Understanding the CSS animation-fill-mode Property</a>. You shouldn't need to worry about this setting too much though the default should work well in like 99% of circumstances.

##Predefined keyframe animations

Ok, now for another scenario. What if we want to apply the same effect to a range of different elements, possibly even with different timings? If we used the kf-animate mixin to do this, yes it would work but we'd also have a whole heap of duplicated css in our output file. What we really want to be able to do is state the keyframes once but refer back to it multiple times with different timings. This is when the `kf-definition` and `kf-predefined` mixins come in handy.

`````````````SASS
//define a set of keyframes and then refer back to it multiple times with different timings

.parent {
	&-child {
		$fadeInOut:
			(opacity: 0),
			(opacity: 1),
			(opacity: 0),
		;
		@include M-kf-definition(fadeInOut, $fadeInOut);
		&--anim1 {
			@include M-kf-predefined(fadeInOut, 1s);
		}
		&--anim2 {
			@include M-kf-predefined(fadeInOut, 2s);
		}
	}
}
```````````````````````
```````````````````````CSS
/*CSS output*/
@-webkit-keyframes fadeInOut {
	0% { opacity: 0; }
	50% { opacity: 1; }
	100% { opacity: 0; }
}
@keyframes fadeInOut {
	0% { opacity: 0; }
	50% { opacity: 1; }
	100% { opacity: 0; }
}
.parent__child--anim1 {
	-webkit-animation: fadeInOut 1s infinite linear both;
	animation: fadeInOut 1s infinite linear both;
}
.parent__child--anim2 {
	-webkit-animation: fadeInOut 2s infinite linear both;
	animation: fadeInOut 2s infinite linear both;
}
```````````````````````

The variables for `kf-definition` are simply the animation name, followed by the animation set. The variables for `kf-predefined` are the same as `kf-animate` except without the `$keyframes` variable.

`````````````SASS
@include M-kf-definition($name, $keyframes);
@include M-kf-predefined($name, $timing: 1s, $loops: infinite, $ease: linear, $fill: both);
```````````````````````