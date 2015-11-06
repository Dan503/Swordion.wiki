
##Summary

The gradient mixin is a robust gradient generator. You can generate any gradient you want with this mixin even the really complex ones. It doesn't support multiple backgrounds though.

##Basic usage

````````SCSS
@include M-grad ([color1 or color list], [color2 or type], [type or settings], [settings]);
````````

Here is a basic vertical gradient:

```````SCSS
//2 color vertical gradient
@include M-grad(#ccc, #000);
``````````

Yep that's it. Vertical 2 color gradients are the most common types of gradients on the web so I've made it the default. The first color refers to the top color, the second color refers to the bottom color

If you want to change it to a horizontal gradient you can do this (1st color left, 2nd color right):

```````SCSS
//2 color horizontal gradient
@include M-grad(#ccc, #000, h);
``````````

What about a gradient on an angle?

```````SCSS
//2 color gradient on 25 degree angle
@include M-grad(#ccc, #000, 25deg);
``````````

What about color stops?

```````SCSS
//2 color vertical gradient with color stops
@include M-grad(#ccc 20%, #000 80%);
``````````

##Radial gradients

Radial gradients are just as simple but they also have some extra options you can play around with.

```````SCSS
//2 color basic radial gradient
@include M-grad(#ccc, #000, radial);
``````````

In that example, it is an ellipse in the center of the element that will contain itself inside its containing element. The first color refers to the color in the center of the circle. The second color refers to the color on the rim of the circle.

You can do a lot more with radial gradients than that though and Swordion makes it easy to access the full feature set of radial gradients.

```````SCSS
//2 color advanced radial gradient
@include M-grad(#ccc, #000, radial, (
	radial-pos: top left,
	radial-type: circle,
	radial-range: farthest-corner
));
``````````

In that example, the radial gradient will start in the top left corner, it will always be a circle no matter what shape it's container is, and it will stretch the gradient all the way to the bottom right (ie. the farthest) corner.

##Multi-gradient

\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\ Needs doing \\\\\\\\\\\\\\\\\\\\\\\\\\\

##Other advanced settings

```````SCSS
//2 color advanced vertical gradient that:
// - repeats,
// - has a custom back up background and
// - has the IE polyfill turned off
@include M-grad(#ccc 0px, #000 20px, v, (
	repeat: true,/*default = false*/
	backup: #000,/*default = blend of first and last color */
	ie-polyfill: false,/*default = true*/
));
``````````

In that example, we see the other available advanced options. `repeat:true` will only be noticable if you have set a stop point on the last color value that is less than 100%. When the gradient reaches that stop point, instead of continuing on in a solid color, it will repeat the gradient starting from the first color.

The backup defaults to a blend of the first and last colors. You can override this using the `backup` setting with whatever you want. It outputs into a standard `background` css attribute so you can even put an image in there if you like.

With IE8 and 9, if the gradient is a strict vertical or horizontal gradient, it will apply the gradient using the IE `filter` polyfill method. If you don't want the filter applied for whatever reason, you can easily turn it off by setting `ie-polyfill` to `false`.








##Outdated notes...

This mixin uses filter based gradients for IE8 so it will still appear there if it is either a vertical or horizontal gradient. The gradient will not appear in IE9 though. To get it to appear in IE9, you will need to also use @include M-ie-grad(…);

Stored in: _backgrounds.scss
Usage:
@include M-grad (#fff, #000);
Standard vertical gradient from top to bottom

@include M-grad (#fff, #000, h);
A gradient with a type modifier that makes it horizontal (colour goes left to right)

@include M-grad (#fff, #000, v, 25%, 85%);
A vertical gradient (that’s what the “v” is for) that incorporates colour stops.

@include M-grad (#fff, #000, $backup: #000);
A vertical gradient with a defined backup for browsers that don’t support gradients.
@include M-multi-grad(colour-array, type, backup)
This mixin has slightly less browser support than M-grad but it makes it easy to incorporate multi colour gradients. Don’t worry, it works in all modern browsers. It just doesn’t generate anything for IE8.

Stored in: backgrounds.scss
Usage:
$gradient:
   #000 0%,
   #ccc 50%,
   #fff 100%;

@include M-multi-grad($gradient, v)

Notice that the gradient is separate from the actual mixin. You could just put brackets around it but I think this method is cleaner.

The default type for the multi gradient is horizontal so a vertical multi-grad needs the type modifier.
@mixin M-ie-grad(colour1, colour2, type)
Creates a gradient for IE8 and 9 by using the filter method.
Defaults to a vertical gradient. Only accepts vertical or horizontal gradient types. I like using this to create a gradient back up for the multi-grad mixin.
(Warning: using a filter gradient in IE9 will prevent the element from displaying rounded corners)
Usage:
@include M-grad (#fff, #000, h);
Standard vertical gradient from left to right
