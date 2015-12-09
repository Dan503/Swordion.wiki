There is a class system that permeates throughout the whole of Swordion... or at lest I try to make it run through the whole kit as best I can. It is a slightly altered version of the <a href="http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/" title="learn more about BEM naming conventions">BEM</a> class naming convention.

This is basically how the naming system works:

````````````````````
//this type of class is given to the element that wraps around (or is in itself) a self contained module
.moduleName

//this type of class is added to the individual elements that make up a module
.moduleName__elementName

//if an elements state is in an alternate state from the default state (a *modified* element),
//it is given a class like this with 2 dashes before the modifier name
.moduleName__elementName--modifierName

//If a class is used by js, "-JS" goes at the end of the class. This makes it easier to understand where the class comes from and it goes at the end since it makes it easier to write rules for it that way in SASS
.moduleName__elementName--modifierName-JS

//"TK-" stands for "Tool Kit". These are functional classes that serve a specific purpose
.TK-functionName

//single dashes are miscellaneous and just used to help add grouping to class names that don't quite fit into the basic "module, element, modifier" structure.
//often used to separate a number from a word or add an extra detail to a modifier class
.moduleName__elementName-1
.moduleName__elementName--modifierName-typeName
```````````````````

This is pretty much the same as regular BEM syntax except it is using camel case instead of dashes to separate words.

`````
//classic BEM structure
.module-name__element-name--modifier-name
`````

I hope based off that one example you can see why I have chosen to make it camel case. Using camel case clearly groups the words that belong together under the same part of the class. Every dash and underscore clearly separates each segment of the class and it's clear what each bit represents. At a glance, the standard BEM structure is confusing with dashes and underscores all over the place. I think This method is simply easier to read.

Here is an example of how you would use the classes in your Sass code:

##HTML
```````````html
<div class="navMenu">
	<a id="navMenu__toggle" class="navMenu__toggle" href="#">Toggle menu</a>
	<ul id="navMenu__list" class="navMenu__list">
		<li class="navMenu__item"><a href="/page1" class="navMenu__link">Home</a></li>
		<li class="navMenu__item"><a href="/page2" class="navMenu__link navMenu__link--isActive">About</a></li>
		<li class="navMenu__item"><a href="/page3" class="navMenu__link">Contact</a></li>
	</ul>
</div>
````````````

##SASS
````````SCSS
.navMenu {
	&__toggle {
		display: block;
		padding: 10px 20px;
		background: #000;
		color: #fff;
	}
	&__list {
		list-style: none;
		text-align: center;
		padding: 0;
	}
		&__item {
			display: inline-block;
		}
			&__link {
				display: block;
				padding 10px;

				&--isActive {
					background: #000;
					color: #fff;
				}
			}
}
```````

##Generated CSS
````````````css
.navMenu__toggle { display: block; padding: 10px 20px; background: #000; color: #fff; }

.navMenu__list { list-style: none; text-align: center; padding: 0; }

.navMenu__item { display: inline-block; }

.navMenu__link { display: block; padding: 10px; }

.navMenu__link--isActive { background: #000; color: #fff; }

```````````