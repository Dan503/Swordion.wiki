Swordion features a robust responsive grid system that is based on fractions. It uses flexbox styling with table or floated styling (depending on context) as a backup for Browsers that don't support flexbox.

##In this section

* [[Setting grid column widths|https://github.com/Dan503/Swordion/wiki/The-grid-system#setting-grid-column-widths]]
  * [[Using the colspan feature|https://github.com/Dan503/Swordion/wiki/The-grid-system#using-the-colspan-feature]]
* [[Nesting grids|https://github.com/Dan503/Swordion/wiki/The-grid-system#using-the-colspan-feature]]
* [[Enable wrapping for multiple rows|https://github.com/Dan503/Swordion/wiki/The-grid-system#enable-wrapping-for-multiple-rows]]
* [[Using the grid system for horizontal nav bars|https://github.com/Dan503/Swordion/wiki/The-grid-system#using-the-grid-system-for-horizontal-nav-bars]]
* [[Adding gutters|https://github.com/Dan503/Swordion/wiki/The-grid-system#adding-gutters]]
  * [[Applying gutter spacing to the outer edges|https://github.com/Dan503/Swordion/wiki/The-grid-system#using-the-colspan-feature]]
* [[Adding borders to cells|https://github.com/Dan503/Swordion/wiki/The-grid-system#adding-borders-to-cells-with-a-gutter]]
  * [[Adding borders to cells WITHOUT gutters|https://github.com/Dan503/Swordion/wiki/The-grid-system#adding-borders-to-cells-without-gutters]]

##Setting grid column widths

Here is a basic example of how to set a shared grid column width:

```````HTML
<!-- Setting a shared column width -->
<div class="grid grid--cols-4">
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````

In this example, it would generate 4 columns of equal width across the page. At certain break points, the columns automatically alter their width to a more appropriate size. For example, if the grid is given the class "grid--cols-4", currently at the "tablet" breakpoint (defined in the "break-points.scss" config file) the width of the columns change from 25% to 50%.

Here is a full list of available grid column width classes and what their break points are (all of this can be altered in the "columns.scss" config file):

- <strong>grid--cols-1</strong>
  - Default column width: 100%;
  - Break points: none;
  - (Useful for when you still want access to the grid classes but you don't actually want any columns.)

- <strong>grid--cols-2</strong>
  - Default column width: 50%;
  - Break points:
     - breaks at 'mobile' (600px) to 100% width;

- <strong>grid--cols-3</strong>
  - Default column width: 33.33333%;
  - Break points:
     - breaks at 'mobile' (600px) to 100% width;

- <strong>grid--cols-4</strong>
  - Default column width: 25%;
  - Break points:
     - breaks at 'tablet' (960px) to 50% width;
     - breaks at 'mobile' (600px) to 100% width;

- <strong>grid--cols-5</strong>
  - Default column width: 20%;
  - Break points:
     - breaks at 'tablet' (960px) to 33% width;
     - breaks at 'mobile' (600px) to 50% width;
     - breaks at 'small' (480px) to 100% width;

- <strong>grid--cols-6</strong>
  - Default column width: 16.66667%;
  - Break points:
     - breaks at 'tablet' (960px) to 33.33% width;
     - breaks at 'mobile' (600px) to 50% width;
     - breaks at 'small' (480px) to 100% width;

###Using the colspan feature

<strong>(Columns that take up the space of more than 1 column)</strong>

Here is an example of how to use the colspan feature:

```````HTML
<!-- Adding an extra wide column -->
<div class="grid grid--cols-4">
	<div class="grid__cell grid__cell--span-2"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````

In this example the first column will take up 50% of the width while the other two columns will take up only 25% of the width. That is the basic premise of using the `grid__cell--span-#` modifier.

The class works as you would expect. The grid set to thids only accepts `--span-2` where as a grid set to sixths can accept `grid__cell--span-2` all the way to `grid__cell--span-5`.

<strong>WARNING!</strong> Using the `grid__cell--span-#` feature doesn't scale well, extra module specific styling will be needed for smaller screen sizes. If you are using the `grid__cell--span-#` feature I'd recommend adding the `grid--disableMQs` class to the grid div. This will prevent the usual snapping at break points and allow you to add your own module based media queries in without interference from the default styles.

```````HTML
<!-- Disabling the default Media Queries to make module based Media Queries easier -->
<div class="grid grid--cols-4 grid--disableMQs">
	<div class="grid__cell grid__cell--span-2"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````

##Nesting grids

Disabling the media queries also really comes in handy when you need to nest grids inside one another.

```````HTML
<!-- Nesting grids inside one another and disabling the inner grid Media Queries -->
<div class="grid grid--cols-2">
	<div class="grid__cell">
		<div class="grid grid--cols-3 grid--disableMQs">
			<div class="grid__cell"><!-- grid content --></div>
			<div class="grid__cell"><!-- grid content --></div>
			<div class="grid__cell"><!-- grid content --></div>
		</div>
	</div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````

##Enable wrapping for multiple rows

Originally I had this turned on by default but it caused issues in IE so this needs to be enabled with the `grid--enableWrapping` class if you want multiple wrapping rows.

Don't worry, media queries still work if this isn't enabled. It only affects desktop sized screens.

```````HTML
<!-- Nesting grids inside one another and disabling the inner grid Media Queries -->
<div class="grid grid--cols-2 grid--enableWrapping">
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````



##Using the grid system for horizontal nav bars

When you have horizontal navigation, there are a lot of common difficulties to overcome:
 - Longer items need more space than smaller items
 - Everything needs to look evenly spaced
 - If the text wraps, the smaller text should be vertically center aligned
 - It needs to be able to wrap elements to the next line so it doesn't break on mobile devices
 - links need to take up the full size of the box it is in for the best user experience.

Since the grid system is powered by the flexbox css property (in modern browsers) the grid classes are able to take care of most of this for us.

```````HTML
<!-- Example of how to use the grid system for a navigation module -->
<nav>
	<ul class="grid grid--hasInners grid--vAlign navExample">
		<li class="grid__cell navExample__item">
			<a href="#item1" class="grid__inner navExample__link">Very long item that is probably too long for navigation</a>
		</li>
		<li class="grid__cell navExample__item">
			<a href="#item2" class="grid__inner navExample__link">short</a>
		</li>
		<li class="grid__cell navExample__item">
			<a href="#item3" class="grid__inner navExample__link">Normal sized item</a>
		</li>
		<li class="grid__cell navExample__item">
			<a href="#item4" class="grid__inner navExample__link">looooo ooooooooo ooooooooo oooong</a>
		</li>
	</ul>
</nav>
```````

A few things to note:

<strong>no grid--cols-[count] class</strong><br>
Yep that's right, you don't need to set a `grid--cols-#` class for the grid to work. If no width class is provided then it will automatically determine how wide the columns should be based on the content inside the grid cell (which is perfect for a horisontal nav bar). I'd recommend setting widths with module based media queries for smaller screen sizes though.

<strong>grid--hasInners</strong><br>
In order to ensure that the `<a>` elements inside the `<li>` elements take up the full height of the grid cell, the `grid--hasInners` class is used and the `<a>` elements are given the `grid__inner` class.

<strong>grid--vAlign</strong><br>
This is the part that vertically center aligns the text inside the link if the links around it have split to 2 lines already.

<strong>navExample module classes</strong><br>
"navExample", "navExample__item" and "navExample__link" aren't part of the grid class set. To add custom styling to the nav, you need these "navExample" module classes to target the nav properly in the SASS files.

**Warning: The content below this point is a little bit out of date**

##Adding gutters

(Feature creates white borders instead of transparent gutters in IE8)

A lot of the time you don't want your grid cells to be hard up against one another. In those scenarios, we want to add a gutter to our grid.

```````HTML
<!-- Adding a 20px gutter between the grid cells-->
<div class="grid grid--cols-4 grid--gutter-20">
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
	<div class="grid__cell"><!-- grid content --></div>
</div>
```````

The above example will add a 20px gutter between each column both horizontally and vertically.<br>
Available gutter classes can be edited in the grid config file.

##Adding borders to cells with a gutter

To make life easier, the grid system has a `grid--border-#` modifier class that can be applied to it. Available border widths can be set in the grid.scss config file in the `$cellBorders` variable.

I origionally did something clever with outline offset but IE11 doesn't support that so I had to go back to the drawing board. Now if you want to add a border to your grid cells you need to apply a `grid--hasInners` class to the main grid element and also add a `grid__inner` element inside the `grid__cell` element for the system to work.

```````HTML
ADDING A BORDER TO GRID CELLS THAT HAVE A GUTTER

<div class="grid grid--cols-4 grid--hasInners grid--gutter-20 grid--border-2">
	<div class="grid__cell">
		<div class="grid__inner"><!-- grid content --></div>
	</div>
	<div class="grid__cell">
		<div class="grid__inner"><!-- grid content --></div>
	</div>
	<div class="grid__cell">
		<div class="grid__inner"><!-- grid content --></div>
	</div>
	<div class="grid__cell">
		<div class="grid__inner"><!-- grid content --></div>
	</div>
</div>
```````


##Adding borders to cells WITHOUT gutters

If you don't need the gutters but you do want the borders (essentially making the grid look like a table) then you don't need to worry about adding the `grid__inner` stuff.

<strong>Note:</strong> To change the color of the border, you need to target both the grid__cell <em>AND</em> the grid itself

```````HTML
ADDING A BORDER TO GRID CELLS THAT DO NOT HAVE A GUTTER

<div class="grid grid--quarters grid--border-3 gridBorderExample">
	<div class="grid__cell gridBorderExample__cell"><!-- grid content --></div>
	<div class="grid__cell gridBorderExample__cell"><!-- grid content --></div>
	<div class="grid__cell gridBorderExample__cell"><!-- grid content --></div>
	<div class="grid__cell gridBorderExample__cell"><!-- grid content --></div>
</div>
```````
```````SASS
SASS:
.gridBorderExample {
	&-cell, & {
		border-color: #fff;
	}
}
```````