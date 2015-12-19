##Summary

The media Query mixin is a powerful tool that lets you create the most common sort of media queries easier and with far better maintainability than ever before. It also allows you to name media queries based on the objective that it is trying to achieve rather than purely the screen size that it activates at.

##In this section

* [[Basic usage|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#basic-usage]]
	* [[Min/Max width|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#minmax-width]]
	* [[IE8 compatibility explained|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#ie8-compatibility-explained]]
	* [[Inside/Outside|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#insideoutside]]
	* [[Full list of media query ranges|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#full-list-of-media-query-ranges]]
* [[MQ variables|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#mq-variables]]
	* [[Naming your media queries|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#naming-your-media-queries]]
	* [[Enhanced maintainability|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#enhanced-maintainability]]
	* [[How to use an MQ variable|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#how-to-use-an-mq-variable]]
	* [[How to avoid issues when minifying the CSS|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#how-to-avoid-issues-when-minifying-the-css]]
* [[Combining media queries|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#combining-media-queries]]
	* [[Media query "or" statements|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#media-query-or-statements]]
	* [[Nesting media queries|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#nesting-media-queries]]
* [[Handling break points|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#handling-break-points]]
	* [[Base break points|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#base-break-points]]
	* [[Local break points|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#local-break-points]]
* [[Global media queries|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#global-media-queries]]

##Basic usage

````````SCSS
@include M-mq($range, $larger-breakpoint: null, $smaller-breakpoint: null){ @content }
````````

###Min/Max width

In this example we state that we want the background of the element to be red by default but change to blue if the screen is less than 600px wide

`````````````SCSS
SASS:

.element {
	background: red;

	@include M-mq(max, 600px){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (max-width: 600px) {
	.element { background: blue; }
}
`````````````


It's just as easy to state a minimum width:

`````````````SCSS
SASS:

.element {
	background: red;

	@include M-mq(min, 600px){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (min-width: 601px) {
	.element { background: blue; }
}
`````````````

Note that in the sass, we state that the width is 600px but it gets outputted as 601px in the CSS. This makes the mixin more intuitive to use and it means you'll never have to worry about that ugly 1px cross over point where `min` and `max` ranges set to the same width display at the same time.

But what about IE8? It can't read media queries so those `min` styles won't appear in IE properly... except they will ;)

###IE8 compatibility explained

This is the primary reason for why IE8 gets it's own style sheet in Swordion. There is a `$fix-mqs` variable in the `/assets/sass/output-files/lt-ie9.scss` file. The media query mixin uses this variable to determine if IE should recieve the styles or not. This variable should be set to the max-width of the design on desktop.

If you use a `min` range in the mixin and the value you give is less than the $fix-mqs variable, the styles will be dumped directly into the css without the media query wrapping.

`````````````SCSS
SASS:

.element {
	background: red;

	@include M-mq(min, 600px){
		background: blue;
	}
	@include M-mq(max, 600px){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted modern CSS:

.element { background: red; }
@media screen and (min-width: 601px) {
	.element { background: blue; }
}
@media screen and (max-width: 600px) {
	.element { background: green; }
}
`````````````
`````````````CSS
outputted IE8 CSS:

.element { background: red; background: blue; }
`````````````

###Inside/Outside

What about those times when you only want a style to be effective within a given range? Perhaps you only want something to be blue if it's a tablet sized screen but not appear on mobile. That is when the `inside` range type come in handy :)

`````````````SCSS
SASS:

.element {
	background: red;

	@include M-mq(inside, 1024px, 600px){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.element { background: blue; }
}
`````````````

Again notice how min-width gets outputted as +1 the value given to avoid potential conflicts.

If you want something to be styled a certain way on mobiles and desktops but not tablets, we can use the `outside` range type:

`````````````SCSS
SASS:

.element {
	background: red;

	@include M-mq(outside, 1024px, 600px){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media not screen and (max-width: 1024px) and (min-width: 601px) {
	.element { background: blue; }
}
`````````````
`````````````CSS
outputted IE8 CSS:

.element { background: red; background: blue; }
`````````````

Yep that's right. If the $fix-mqs variable is higher than the max width of an `outside` range type, the styles will be dumped into the IE style sheet for IE compatibility. The same will also happen if using an `inside` range and the $fix-mqs variable is between the max and minimum width (I doubt that would happen very often though since $fix-mqs is meant to be the maximum width of the design)

###Full list of media query ranges

``````
@include M-mq([range], XXX, YYY){ /*styles*/ }
`````

Single value ranges

``````````````````
	min : 'screen and (min-width: XXX)',
	max : 'screen and (max-width: XXX)',

	min-height : 'screen and (min-height: XXX)',
	max-height : 'screen and (max-height: XXX)',

	ratio : 'screen and (aspect-ratio: XXX)',
	min-ratio : 'screen and (min-aspect-ratio: XXX)',
	max-ratio : 'screen and (max-aspect-ratio: XXX)',

	device-ratio : 'screen and (device-aspect-ratio: XXX)',
	min-device-ratio : 'screen and (min-device-aspect-ratio: XXX)',
	max-device-ratio : 'screen and (max-device-aspect-ratio: XXX)',
`````````````````

Double value ranges

````````````````
	inside : 'screen and (max-width: XXX) and (min-width: YYY)',
	outside : 'not screen and (max-width: XXX) and (min-width: YYY)',

	inside-height : 'screen and (max-height: XXX) and (min-height: YYY)',
	outside-height : 'not screen and (max-height: XXX) and (min-height: YYY)',

	inside-ratio : 'screen and (max-aspect-ratio: XXX) and (min-aspect-ratio: YYY)',
	outside-ratio : 'not screen and (max-aspect-ratio: XXX) and (min-aspect-ratio: YYY)',

	inside-device-ratio : 'screen and (max-device-aspect-ratio: XXX) and (min-device-aspect-ratio: YYY)',
	outside-device-ratio : 'not screen and (max-device-aspect-ratio: XXX) and (min-device-aspect-ratio: YYY)',
``````````````

##MQ variables

There are two very strong reasons for using an MQ variable over writing the media query inline like I've been doing so far.

###Naming your media queries

Have you ever opened up a style sheet, seen a wall of media queries and not have a clue what any of them are for? Ok you probably understood that a certain block of styles was to make the site look good on mobile, but I'm not talking about that. I mean just from looking at the code, were you able to understand _why_ the developer wrote those styles?

Styles in Media queries are always written with a certain objective in mind. Objectives like making the sidebar full width or making the text smaller. Most of the time, these individual objectives are all lumped under the same media query. To make things even more confusing, each of those little objectives may need to touch on multiple elements to achieve the result. Making the sidebar full width might mean making other things wider as well or something.

What if you decide later on that you actually want the sidebar to go full width at a larger screen size? You don't want the text shrinking at that larger screen size though, that's good as it is. Well generally you would need to create a new media query and then scour the styles looking for the side bar related stuff, then cherry pick that stuff out. Often that leads to styles being missed and then you being left all dazed and confused about why your site is looking broken. Wouldn't it be easier if the styles were already broken down into the individual objectives that the styling was trying to achieve?

###Enhanced maintainability

You state the media query once at the top of your SASS file and then you can re-use it as many times as you like. If you need to change it later on, you change it once and it updates across the entire style sheet. In combination with the ability to name the variables based on the objective that they are trying to achieve, MQ variables make working with media queries far easier to maintain.

###How to use an MQ variable

I've come up with a bit of a naming convention for them based on BEM. This is how I write a Media Query variable:

`````````````SCSS
$MQ-[element]--[is/not]-[objective]: ([range], [larger-width], [smaller-width]);
`````````````

Here is the breakdown of what each part means

**$MQ** - MQ at the start tells us it's a media query variable (helps when scanning through the code)

**[element]** - The current element name. So for `.car__door` [element] would be `door`

**[is/not]** - A binary true or false declaration. It can be something like "has" or "no" if that makes more sense grammatically. It just has to have an obvious true/false meaning to it. (Most of the time it will be "is")

**[objective]** - a name for the objective you are trying to achieve. Try to keep it short as possible but still clear.

**([range], [larger-width], [smaller-width])** - the exact same as what you would put between the brackets of the media query mixin if you were doing it inline.

Here is an example of how to use it (the "not" examples are a little unecessary but I've added them for demonstration):

`````````````SCSS
SASS:

$MQ-module--is-altColor: (inside, 1024px, 600px);
$MQ-module--not-altColor: (outside, 1024px, 600px);

.module {
	@include M-mq($MQ-module--not-altColor){
		background: red;
	}

	@include M-mq($MQ-module--is-altColor){
		background: blue;
	}

	&--green {
		@include M-mq($MQ-module--not-altColor){
			background: green;
		}

		@include M-mq($MQ-module--is-altColor){
			background: grey;
		}
	}
}
`````````````
`````````````CSS
outputted CSS:

@media not screen and (max-width: 1024px) and (min-width: 601px) {
	.module { background: red; }
}
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.module { background: blue; }
}
@media not screen and (max-width: 1024px) and (min-width: 601px) {
	.module--green { background: green; }
}
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.module { background: grey; }
}
`````````````

Ahhhhh!!! It's doubling up on Media queries!!! Think of all that extra weight you're adding!!!

Don't worry. The Grunt for Swordion has CSS media query merging built into it's css minification stage. 90% of the time, if you use propper BEM technique to name your classes, this doesn't cause an issue. It does cause issues though if you have a media query at the top of a CSS rule and then you overwrite it further down. It will look fine while you are still using the unminified css but when you switch to the minified version, things won't look right.

###How to avoid issues when minifying the CSS

The following examples refer to this HTML:

`````````````HTML
<div class="module module--modifier">
	<div class="module__element"></div>
</div>
`````````````

If you do this in your SASS file:

`````````````SCSS
SASS that will cause the issue:

$MQ-module--is-altColor: (max, 600px);

.module {
	background: red;

	@include M-mq($MQ-module--is-altColor){
		background: blue;
	}

	&--modifier {
		background: green;
	}
}
`````````````

It will appear incorrectly when minified. The reason it would appear incorrectly is because all media queries are sent to the bottom of the css file when minified. So in the unminified css file, the `.module--green` rule would override the `.module` media query. However in the minified css, the `.module` media query would override the `.module--green` rule.

`````````````CSS
unminified outputted CSS result:

.module { background: red; }
@media screen and (max-width: 600px) {
	.module { background: blue; }
}
.module--modifier { background: green; }
`````````````
`````````````CSS
minified outputted CSS result (not actually minified obviously):

.module { background: red; }
.module--modifier { background: green; }
@media screen and (max-width: 600px) {
	.module { background: blue; }
}
`````````````

So to avoid this, you place the media query _after_ the default and modifier styles:

`````````````SCSS
SASS that doesn't cause the issue:

$MQ-module--is-altColor: (max, 600px);

.module {
	background: red;

	&--modifier {
		background: green;
	}

	@include M-mq($MQ-module--is-altColor){
		background: blue;
	}
}
`````````````

The media query doesn't need to be at the bottom of the nest though. This bit of code would be fine as well since `.module__element` is a completely different element and wont cause any overwriting to happen when styles are applied. I like doing it in this order since it keeps all the `.module` styles together without causing the overide issue in the minification stage.

`````````````SCSS
This SASS also doesn't cause the issue

$MQ-module--is-altColor: (max, 600px);

.module {//default styles go above both the modifier and the media query
	background: red;

	&--modifier {//modifier styles go below default styles but above the media query
		background: green;
	}

	@include M-mq($MQ-module--is-altColor){//the media query
		background: blue;
	}

	&__element {//styles for seperate elements can go after the media query
		background: grey;
	}
}
`````````````

So the general rule to avoid the minification issue is to **always place media queries after the modifiers and default styles**.

Even keeping that rule in mind though, things can sometimes go a little weird when the css is minified so it's good thing to switch to the minified CSS every so often to check there aren't going to be any nasty surprises when you're ready to put the code live. (There is an `$environment` variable in the php config file that lets you easily switch between production and development modes at any time).

<strong>Note:</strong> The CSS doesn't get minified on save. It only minifies when initializing the Grunt task runner. This is to speed up compile time when saving.

##Combining media queries

###Media query "or" statements

Media Query "or" statements are only possible using an MQ variable.

`````````````SCSS
SASS:

$MQ-element--is-blue:
	(inside, 1024px, 980px),
	(max, 600px)
;

.element {
	background: red;

	@include M-mq($MQ-element--is-blue){
		background: blue;
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (max-width: 1024px) and (min-width: 981px), screen and (max-width: 600px) {
	.element { background: blue; }
}
`````````````

This technique is the most useful when you are targeting a module that is inside a container that is changing in width quite frequently. It's a bit harder to make a counter media query for these though since as long as just a single rule in the or statement is true, the styles will take effect. To effectively create a counter media query for one of these multi queries, you need to carefully target all the gaps in the original statement.

`````````````SCSS
SASS:

$MQ-element--is-blue:
	(inside, 1024px, 980px),
	(max, 600px)
;

$MQ-element--not-blue:
	(min, 1024px),/*$MQ-example doesn't go any higher than 1024px*/
	(inside, 980px, 600px)/*$MQ-example doesn't target screen sizes between 980px and 600px.*/
	/*$MQ-element--is-blue covers all screen sizes below 600px so no further queries are needed for the counter query*/
;

.element {
	@include M-mq($MQ-element--is-blue){
		background: blue;
	}
	@include M-mq($MQ-element--not-blue){
		background: red;
	}
}
`````````````
`````````````CSS
outputted CSS:

@media screen and (max-width: 1024px) and (min-width: 981px), screen and (max-width: 600px) {
	.element { background: blue; }
}
@media screen and (min-width: 1025px), screen and (max-width: 980px) and (min-width: 601px) {
	.element { background: red; }
}
`````````````

###Nesting media queries

So the scenario is that you have some styles you want to apply only when both the side bar is full width and the sub heading is hidden. This is the easiest way to do that:

`````````````SCSS
$MQ-sideBar--is-fullWidth: (max, 600px);
$MQ-subHeading--is-hidden: (inside, 800px, 400px);

.module {
	&__sideBar {
		width: 33.33%;
		@include M-mq($MQ-sideBar--is-fullWidth){
			width: 100%;
		}
	}
	&__subHeading {
		@include M-mq($MQ-subHeading--is-hidden){
			display: none;
		}
	}
	&__mainHeading {
		@include M-mq($MQ-sideBar--is-fullWidth){
			@include M-mq($MQ-subHeading--is-hidden){
				background: red;
			}
		}
	}
}
`````````````
`````````````CSS
outputted CSS:

.module__sideBar { width: 33.33%; }
@media screen and (max-width: 600px) {
	.module__sideBar { width: 100%; }
}
@media screen and (max-width: 800px) and (min-width: 401px) {
	.module__subHeading { display: none; }
}
@media screen and (max-width: 600px) and (max-width: 800px) and (min-width: 401px) {
	.module__mainHeading { background: red; }
}
`````````````
I'm looking into a more streamlined way of incorporating combined media queries without having to nest them but currently this is the best available method.

**Warning: **

_outside_, _outside-height_, _outside-ratio_, and _outside-device-ratio_ currently do not support this media query nesting technique.


##Handling break points

###Base break points

```````````
Base break point config file location:

/assets/sass/01-config-SASS/03-breakPoints-MQs-SASS/00-breakPoints--base.scss
````````````

We're human, we hate using numbers instead of words so typing 600px all over the place is a pain in the ass and horrible for maintainability. That's why I've got a config file that lets us define the main break points for the site. I've also got a handy `bp('breakPointName')` function for grabing them whenever you want.

`````````````SCSS
SASS:

$MQ-example: (inside, bp('tablet'), bp('mobile'));

.element {
	background: red;

	@include M-mq($MQ-example){
		background: blue;
	}
}

`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.element { background: blue; }
}
`````````````

Here is a list of the default break points:

``````````SCSS
$breakPoints: (
	'tiny': 350px, /*essentially iphones in portrait view only*/
	'small': 480px,
	'mobile': 600px, /*!MAJOR BREAK POINT!*//*Maximum for strict mobile view*/
	'mid': 770px, /*essentially the maximum for iPads in portrait*/
	'tablet': 960px, /*!MAJOR BREAK POINT!*/ /*tends to be a good place to switch to tablet view*/
	'large': 1024px, /*maximum for iPads in landscape*/
	'page': 1200px, /*!MAJOR BREAK POINT!*//*Point at which the edge of the desktop design meets the edge of the screen*/
);
``````````

###Local break points

If you use the same breakpoint more than once, you should save the breakpoint to a breakpoint variable for easier maintainability.

`````````````SCSS
SASS:

$BP-element--blue-1: 1024px;
$BP-element--blue-2: 980px;
$BP-element--blue-3: 600px;

$MQ-element--is-blue:
	(inside, $BP-element--blue-1, $BP-element--blue-2),
	(max, $BP-element--blue-3)
;

$MQ-element--not-blue:
	(min, $BP-element--blue-1),
	(inside, $BP-element--blue-2, $BP-element--blue-3)
;

.element {
	@include M-mq($MQ-element--is-blue){
		background: blue;
	}
	@include M-mq($MQ-element--not-blue){
		background: red;
	}
}
`````````````

Note that the BP variables are essentially the same as the MQ variables except that they are missing the binary `[is/not]` part of the variable. A breakpoint on it's own doesn't define weather styles are active or not, so it doesn't make sense to give a breakpoint variable a binary operator.

##Global media queries

Quite often, we need to make media queries that can be used across multiple modules. In those situations, it's best to create a global MQ variable. These are stored here:

```````````
/assets/sass/01-config-SASS/03-breakPoints-MQs-SASS/02-mediaQueries--global.scss
````````````

These are just like your usual media query variables except for 2 small differences.

1. I add a "G" after `$MQ` to signify that it is a global variable
2. I include the module name in the variable name

`````````````SCSS
$MQG-nav__item--is-fullWidth: (max, bp('mobile'));
`````````````

This just helps to understand where to find the variable and what it's primary goal is while still being able to use it in other modules.

To take it a step further, I don't usually dump a global MQ variable directly into media query mixins. I'll normally save them to a local media query variable first so that it's easy to disconnect it from the global variable if I need to later. It also helps keep the objectives that the media queries are trying to achieve more accurate.

`````````````SCSS
Using a global MQ variable

$MQ-element--is-altColor: $MQG-nav__item--is-fullWidth;

.module {
	background: red;

	@include M-mq($MQ-element--is-altColor){
		background: blue;
	}
}
`````````````