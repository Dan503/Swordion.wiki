##In this section
* [[Variable naming system|]]
  * Base variables
    * Base colors
    * Base break points

##Variable naming system
Swordion works off a `base > global > module` sort of system when naming variables.

###Base variables
Base variables are the most general variables used in Swordion. They are the foundation that the other two variables types refer back to. There are only 2 types of base variable:

####Base colors

Base colors are found in `/assets/sass/00-config/00-colors--base.scss`. Base colors are named after the colors actual name followed by the colors lightness compared to the other shades of the same color. It is also preceded by a `$CB-` prefix to say that it is a color variable ("C") and that it is also a base variable ("B"). There are 5 main names that the color can be split into in terms of lightness:

1. pale
0. light
0. mid
0. dim
0. dark

This can be extended out to this if needed:

1. paler
0. pale
0. lighter
0. light
0. midLight
0. mid
0. midDark
0. dim
0. dimmer
0. dark
0. darker

It is **far easier** to set up all your variable colors at the very beginning of a project rather than jumping straight in and trying to constantly shoehorn new colors into the system. This will be easiest if you are able to get a swatch pallet off the designer with every color they used in the site.

Here is an example of what a basic color config would look like:

`````````````SCSS
//Base colors example

$CB-blue-pale: #c9d9eb; //lightest
$CB-blue-light: #0084b4;
$CB-blue-mid: #2578a7;
$CB-blue-dim: #1f3768;
$CB-blue-dark: #0f163c; //darkest
`````````````

In order to help make it easier to select hover colors while building your site, I recommend also creating base hover colors. A base hover color ends in `--hover`. We then `tint()` or `shade()` the regular base color by a percentage depending on if the color is light or dark. typically, it's best to make dark colors darker (shade) and light colors lighter (tint) to help prevent text becoming unreadable on hover.

`````````````SCSS
//Creating base hover colors

$hoverModifier: 50%;

$CB-blue-pale: #c9d9eb; //lightest
$CB-blue-light: #0084b4;
$CB-blue-mid: #2578a7;
$CB-blue-dim: #1f3768;
$CB-blue-dark: #0f163c; //darkest

   //blue hover states
   $CB-blue-pale--hover: tint($CB-blue-pale, $hoverModifier);
   $CB-blue-light--hover: tint($CB-blue-light, $hoverModifier);
   $CB-blue-mid--hover: shade($CB-blue-mid, $hoverModifier);
   $CB-blue-dim--hover: shade($CB-blue-dim, $hoverModifier);
   $CB-blue-dark--hover: shade($CB-blue-dark, $hoverModifier);
`````````````
