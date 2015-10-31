##Summary

The media Query mixin is a powerful tool that lets you create the most common sort of media queries easier and with far better maintainability than ever before. It also allows you to name media queries based on the objective that it is trying to achieve rather than purely the screen size that it activates at.

##In this section

* [[Basic usage|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#basic-usage]]
* [[Using $MQ-xxxxx variables|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#using-mq-xxxxx-variables]]
* [[Media Query "or" statements|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#media-query-or-statements]]
* [[Media Query Break points|https://github.com/Dan503/Swordion/wiki/The-media-query-mixin#media-query-break-points]]

##Basic usage

````````SCSS
@include M-mq($range, $start-breakpoint: null, $end-breakpoint: null){ @content }
````````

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

This is the primary reason for why IE8 gets it's own style sheet Swordion. There is a `$fix-mqs` variable in the `/assets/sass/output-files/lt-ie9.scss` file. The media query mixin uses this variable to determine if IE should recieve the styles or not. This variable should be set to the max-width of the design on desktop.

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

But what about those times when you only want a style to be effective within a given range? Perhaps you only want something to be blue if it's a tablet sized screen but not appear on mobile. That is when the `inside` range type come in handy :)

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



##Using MQ variables

There are two very strong reasons for using an MQ variable over writing the media query inline like I've been doing so far.

###MQ variables allow you to name your media queries.

Have you ever opened up a style sheet, seen a wall of media queries and not have a clue what any of them are for? Ok you probably got that a certain block of styles was to make the site look good on mobile but I'm not talking about that. I mean just from looking at the code, were you able to understand _why_ the developer wrote those styles?

Styles in Media queries are always written with a certain objective in mind. Objectives like making the sidebar full width or making the text smaller. Most of the time, these individual objectives are all lumped under the same media query. What if you decide later on that you actually want the sidebar to go full width at a larger screen size? You don't want the text shrinking at that larger screen size though, that's good as it is. Well generally you would need to create a new media query and then scour the styles looking for the side bar related stuff, then cherry pick that stuff out. Often that leads to styles being missed and then you being left all dazed and confused about why your site is looking broken. Wouldn't it be easier if the styles were already broken down into the individual objectives that the styling was trying to achieve?

###MQ variables are FAR better for maintainability.

You state the media query once at the top of your SASS file and then you can re-use it as many times as you like. If you need to change it later on, you change it once and it updates across the entire style sheet. In combination with the ability to name the variables based on the objective that they are trying to achieve, MQ variables make working with media queries far easier to maintain.

###How to use an MQ variable

I've come up with a bit of a naming convention for them based on BEM. This is how I write a Media Query variable:

`````````````SCSS
$MQ-[element]--[is/not]-[objective]: ([range], [max-width], [min-width]);
`````````````

Here is an example of how to use it:

`````````````SCSS
SASS:

$MQ-element--is-altColor: (inside, 1024px, 600px);

.element {
	background: red;

	@include M-mq($MQ-element--is-altColor){
		background: blue;
	}

	&--green {
		background: green;

		@include M-mq($MQ-element--is-altColor){
			background: grey;
		}
	}
}
`````````````
`````````````CSS
outputted CSS:

.element { background: red; }
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.element { background: blue; }
}
.element--green { background: green; }
@media screen and (max-width: 1024px) and (min-width: 601px) {
	.element { background: grey; }
}
`````````````

Ahhhhh!!! It's doubling up on Media queries!!! Think of all that extra weight you're adding!!!

Don't worry. The Grunt for Swordion has CSS media query merging built into it's css minification stage. 90% of the time, if you use propper BEM technique to name your classes, this doesn't cause an issue. It does cause issues though if you have a media query at the top of a CSS rule and then you overwrite it further down. It will look fine while you are still using the unminified css but when you switch to the minified version, things won't look right.

###How to avoid issues when minifying the CSS

If this is your HTML:

`````````````HTML
<div class="module module--modifier">
	<div class="module__element"></div>
</div>
`````````````

And you do this in your SASS file:

`````````````SCSS
SASS that will cause the issue:

$MQ-element--is-altColor: (max, 600px);

.module {
	background: red;

	@include M-mq($MQ-element--is-altColor){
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

So as a general rule, _always_ place the media query for a rule at the bottom of the nest:

`````````````SCSS
SASS that doesn't cause the issue:

$MQ-element--is-altColor: (max, 600px);

.module {
	background: red;

	&--modifier {
		background: green;
	}

	@include M-mq($MQ-element--is-altColor){
		background: blue;
	}
}
`````````````

Actually no, I should clarify, this would be fine as well since `.module__element` is a completely different element and wont cause any overwriting to happen when styles are applied. I actually prefer this method since it keeps all the `.module` styles together

`````````````SCSS
This SASS also doesn't cause the issue (and is my prefered way of writing):

$MQ-module--is-altColor: (max, 600px);

.module {
	background: red;

	&--modifier {
		background: green;
	}

	@include M-mq($MQ-module--is-altColor){
		background: blue;
	}

	&__element {
		background: grey;
	}
}
`````````````

So the general rule is **always place media queries after the modifiers and default styles**.










 will need to test your site after switching to the minified css to make sure there aren't any nasty surprises waiting for you.

The CSS doesn't get minified on save. It only minifies when initializing the Grunt task runner. This is to reduce save time.

##Media Query "or" statements

Media Query "or" statements are only possible using a `$MQ-xxxxx` variable.

`````````````SCSS
SASS:

$MQ-example:
	(inside, 1024px, 980px),
	(max, 600px)
;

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
@media screen and (max-width: 1024px) and (min-width: 981px), screen and (max-width: 600px) {
	.element { background: blue; }
}
`````````````

This technique is the most useful when you are targeting a module which is inside a container which is changing in width quite frequently. It's a bit harder to make a counter media query for these though since as long as just a single rule in the or statement is true, the styles will take effect. To effectively create a counter media query for one of these multi queries, you need to carefully target all the gaps in the original statement.

`````````````SCSS
SASS:

$MQ-example:
	(inside, 1024px, 980px),
	(max, 600px)
;

$MQ-example--false:
	(min, 1024px),//$MQ-example doesn't go any higher than 1024px
	(inside, 980px, 600px)//$MQ-example doesn't target screen sizes between 980px and 600px.
	//$MQ-example covers all screen sizes below 600px so no further queries are needed for the counter query
;

.element {
	@include M-mq($MQ-example){
		background: blue;
	}
	@include M-mq($MQ-example--false){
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

##Media Query Break points

We're human, we hate using numbers instead of words so typing 600px all over the place is a pain in the ass and horrible for maintainability. That's why I've got a `break-points.scss` config file in the `/assets/sass/00-config/` folder. I've also got a handy `bp('breakPointName')` function for grabing them whenever you want.

`````````````SCSS
SASS:

$MQ-example: inside, bp('tablet'), bp('mobile');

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