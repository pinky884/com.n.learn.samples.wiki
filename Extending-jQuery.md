Extending jQuery

jQuery can be extended in 2 ways.
1.Using plugin concept -- $.fn.<<pluginName>> = function(){};
1.Using jQuery.extend
       ` $.extend({},$.fn.somePlugin.options.options)`
        `$.extend($.fn.somePlugin,$.fn.someOtherPlugin,{`
         `// body`
        `});`

jQuery.extend takes 2 or 3 arguments. for 3 arguments, u can specify the prototype of the object that gets inherited to the left most object.
3. Using jQuery widget factory -- $.widget("namespace.name",{});
$.widget("namespace.name",someExistingWidget,{});


_**Jquery Plugin creation best practises**_

1.
`;function($,window,document,undefined){`
	`$.fn.somePlugin = function(options){`
		`options = $.extend({},$.fn.somePlugin.options,options);`
	`};`
	`$.fb.somePlugin.options = {`
		`"width":"20px",`
		`"height":"10px"`
	`};`
`}(jQuery,window,document);`


* ; is used before function in order to avoid syntax error when plugin is used by other developers/during minification as chances of error due to missing semicolon is common.
* window,document easy references can be obtained in the plugin there by improving performance as dom need not be queried.
* undefined is passed in order to avoid errors with plugin when used by other developers/ when used with other frameworks.

setting options value ex - 
// overriding default value
`$("<<selector>>").somePlugin{"width":"100px"};`

2. Using default options along with plugin
`;function($,window,document,undefined){`
	`$.fn.somePlugin = function(options){`
		`options = $.extend({},$.fn.somePlugin.defaults,options);`
	`};`
	`$.fb.somePlugin.defaults = {`
		`"width":"20px",`
		`"height":"10px"`
	`};`
`}(jQuery,window,document);`

Difference between default and options is that value set using options gets applied only to that particular plugin instance.
whereas default options defined gets applied to all instances of the plugin instantiated before or after definition.

1. Make private functions private so that they cannot be accessed outside the plugin

`;function($,window,document,undefined){`
	`$.fn.somePlugin = function(options){`
		`function privateFunc(){`
			`// function body.`
		`}`
		`return $.each(function(){`
			`var data = privateFunc();`
		`})`
	`};	`
`}(jQuery,window,document);`

1. Allow public functions to be modified outside plugin.
`;function($,window,document,undefined){`
	`$.fn.somePlugin = function(options){`
		`$.fn.somePlugin.publicFunc = function(data){`
			`//body to perform some operation.`
		`}`
	`};`
	`// override publicFunc based on need`
	`$.fn.somePlugin.publicFunc = function(data){`
		`// overide default functionality`
	`};`
`}(jQuery,window,document);`

1. namespace the events raised in the plugin so that the event does not conflict with events defined in other plugins.
`;function($,window,document,undefined){`
	`$.fn.somePlugin = function(options){`
		`init: function(){`
			`$._trigger("somePlugin.afterPluginLoad",{`
				`//send event realted info.`
			`});`
		`},`

		`$(window).bind("somePlugin.afterPluginLoad",function(event){`
			`// body`
		`});`
	`};	`
`}(jQuery,window,document);`

events are raised in the plugin using _trigger method.

1. Store any plugin related information in $.data.
Ex: `$.data("somePlugin",{`
	`width: 1,`
	`title: 'my dashboard'`
`})`

$data = $.data("somePlugin"); // returns all the data set in data object of jQuery.

**REFERENCES**
http://www.smashingmagazine.com/2011/10/11/essential-jquery-plugin-patterns/


**ADVANTAGES OF USING JQEURY WIDGET FACTORY**
* ready methods available to create,init,enable,disable and destroy widget
* namespace and prototype creation
*    - a psuedoselector for the widget is readily defined for the widget.
* ability to override default options with options
* methods for setting/updating changes in plugin options
* plugin instance accesible via object's store _DATA_
