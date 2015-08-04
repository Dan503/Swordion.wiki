##In this section:

* [[The problem with writing BEM in JS|https://github.com/Dan503/Swordion/wiki/The-JavaScript-system#the-problem-with-writing-bem-in-js]]
* [[Using Variables instead|https://github.com/Dan503/Swordion/wiki/The-JavaScript-system#using-variables-instead]]
* [[The Swordion solution|https://github.com/Dan503/Swordion/wiki/The-JavaScript-system#the-swordion-solution]]
  * <a href="#swordion-js-targeting-functions">Swordion JS targeting functions</a>
  * <a href="#swordion-mod-functions">Swordion "mod" functions</a>

##The problem with writing BEM in JS

Using the BEM naming convention in javascript is painful. For example take a look at this simple bit of code that replicates the jQuery toggleClass() method when clicking an element:

```````````html
<button class="moduleName__elementName">element</button>
````````````
```````javascript
//classic javascript
$('.moduleName__elementName').click(function(){
	if($(this).hasClass('moduleName__elementName--modifierName')){
		$(this).removeClass('moduleName__elementName--modifierName');
	} else {
		$(this).addClass('moduleName__elementName--modifierName');
	}
});
`````````````

Look at all that horrible repetition! So what is the easiest way to reduce the repetition in with javascript? variables!

##Using Variables instead

So this is how that ends up looking if we save things into variables:

```````````html
<button class="moduleName__elementName">element</button>
````````````
```````javascript
//Using variables
var element = 'moduleName__elementName',
	element_modifier = 'moduleName__elementName--modifierName';

$('.'+element).click(function(){
	if($(this).hasClass(element_modifier)){
		$(this).removeClass(element_modifier);
	} else {
		$(this).addClass(element_modifier);
	}
});
`````````````

That&rsquo;s getting better but Swordion is all about keeping things modular. We want to be able to make a clear distinction between what is used in javascript and what is used in CSS. Targeting a class in our JS means that the thing we are using to trigger the JS is highly likely to be used for styling. If that happens, and later down the line we decide that we want `.otherElement` to trigger the js instead of `.elementName`, we have to go back and alter our code. That is why Swordion uses `data-jshook` attributes instead.

Targeting data attributes can be a bit annoying in JS:

```````````html
<button class="moduleName__elementName" data-jshook="moduleName__functionName">element</button>
````````````
```````javascript
//Using variables
var functionName = 'moduleName__functionName',
	element_modifier = 'moduleName__elementName--modifierName';

$('[data-jshook*="'+element+'"]').click(function(){
	if($(this).hasClass(element_modifier)){
		$(this).removeClass(element_modifier);
	} else {
		$(this).addClass(element_modifier);
	}
});
`````````````

##The Swordion solution

Swordion gives you tools for using these js hooks easily.

```````````html
<button class="moduleName__elementName" data-jshook="moduleName__functionName">element</button>
````````````
```````javascript
//The Swordion approach

var module_moduleName = 'moduleName'; //#1

module = module_moduleName; //#2

moduleTargets[module] = {//#3
	//js hooks
	functionName : module+'__functionName',//#4

	//class modifiers
	elementName_modifier: module+'__elementName--modifierName-JS',//#5
};

$(Hook('functionName')).click(function(){ //#6
	module = module_moduleName;//#7
	if($(this).modHasClass('element_modifier')){//#8
		$(this).modRemoveClass('element_modifier');
	} else {
		$(this).modAddClass(element_modifier);
	}
});
`````````````

Firstly, you need to understand that this would typically go into it's own JS file under this directory: /assets/js/modules/constant/
Also this file would only hold the code for a single module and would be named after that module. So in this case the file would be called "moduleName.js".

Now here is a run down of the code above:

1. Sets the name of this module. This must be the same as the first portion of the data-jshook attribute.
2. The "module" variable *must* be called "module" here. It is required for the targeting functions to work.
3. This line will always be the same in every module based JS file. It is essentially the thing that declares the list of hooks and classes that this particular module uses.
4. This is a hook name. This would be named after the function that hook is used for.
5. This is a class modifier name. These would be classes that can be used in both CSS and JS for changing an elements state
6. This line shows how to call for a js hook. The equivalent of this line in regular jQuery looks like this: `$('[data-jshook^="module__function "], [data-jshook*=" module__function "], [data-jshook$=" module__function"], [data-jshook="module__function"]')`. See how much smaller it makes it? The reason for the selector being so long is to ensure jQuery treats the hooks similarly to classes (as in spaces are used to seperate multiple hooks). Just using `[data-jshook*="module__function"]` means `$('[data-jshook*="moduleName__functionName"])` could also target `'<div data-jshook="moduleName__functionName--modifier"></div>`.
7. This needs to be re-declared inside any function that happens outside of the initial page load. It is how the targeting functions understand what module you are referring to. I realise that re-declaring this line all the time isn't all that nice but I haven't found a better way of doing it.
8. This is an example of using one of the mod class methods Swordion comes with. It works the same way as the jQuery class manipulator functions except it has "mod" (short for module) at the front and knows to expect something from the moduleTargets object instead of an exact match with the html.

###Swordion JS targeting functions

`````````````````````````JS
//Returns a data-jshook attribute selector (needs to be like this so they are treated similarly to classes)
Hook('xxx') => '[data-jshook^="module__function "], [data-jshook*=" module__function "], [data-jshook$=" module__function"], [data-jshook="module__function"]'

//returns a CLASS (dot added)
Class('xxx') => ".module__element--modifier"

//returns a SPAN (nothing added)
Span('xxx') => "module__element--modifier"

//returns an ID (hash added)
id('xxx') => "#module__element"
``````````````````````````

###Swordion "mod" functions

``````````````````````````JS
//Adds a class
.modAddClass('xxx') = .addClass(Span('xxx'))

//Removes a class
.modRemoveClass('xxx') = .removeClass(Span('xxx'))

//Toggles a class on/off depending on if the class is already there or not
.modToggleClass('xxx') = .toggleClass(Span('xxx'))

//Checks if an element has the specified class
.modHasClass('xxx') = .hasClass(Span('xxx'))

//Checks if an element has the specified JS hook.
.modHasHook('xxx') = .attr('data-jshook').indexOf(Span('xxx')) > 0
``````````````````````````
