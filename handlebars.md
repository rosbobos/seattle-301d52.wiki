# First thing is first
Make sure you have access to handlebars in your html. https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes recomends downloading handlebars with http://handlebarsjs.com/ 
then there are two ways to access this in the html both will be in a script tag
* src="handlebars-v2.0.0.js"
* srcc="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"

# Next up!
understand that the template for a handlebar is {{}}
these must be placed in a script tag!
the template accesses the library (the link in the html)
templates must be compiled to a JavaScript function before used

# Express your handle
all data put inside {{}} once printed will escape the HTML handlebars
when you want to print HTML you will use {{{}}}
you can nest handlebar expressions which will make it easier to access the data from JavaScript

# Context for the handlebars
an object that gets handlebars gets looked up
since every object in handlebars gets looked up it has context

# Helpers
handlebars don't let you use JavaScript within templates
handlebars instead give you helpers
helpers are functions that you can call from templates
to call a helper use {{helername}}

# Block helpers
block helpers are similar to regular helpers
block helpers however have opening and closing tags built in so they can modify HTML