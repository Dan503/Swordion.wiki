##In this section
* [[Variable naming system|]]
  * Base variables

##Variable naming system
Swordion works off a `base > global > module` sort of system when naming variables.

###Base variables
Base variables are the most general variables used in Swordion. They are the foundation that the other two variables types refer back to. There are only 2 types of base variable:

####colors

Colors are found in `/assets/sass/00-config/00-colors--base.scss`. Base colors are named after the colours actual name followed by the colors lightness compared to the other shades of the same color. It is also preceded by a `$CB-` prefix to say that it is a colour variable and that it is a base variable ("C" for "Color" and "B" for "Base"). There are 5 main names that the colour can be split into in terms of lightness:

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

It is **far easier** to set up all your variable colors at the very beginning of a project rather than jumping straight in and trying to constantly shoehorn new colours into the system. This will be easiest if you are able to get a swatch pallet off the designer with every colour they used in the site.

Here is an example of what a basic color config would look like:

`````````````SASS
$CB-blue-pale: #c9d9eb; //lightest
$CB-blue-light: #0084b4;
$CB-blue-mid: #2578a7;
$CB-blue-dim: #1f3768;
$CB-blue-dark: #0f163c; //darkest
`````````````