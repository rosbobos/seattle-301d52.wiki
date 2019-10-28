# EJS WalkThroughCode videos 1-5
## https://www.youtube.com/watch?v=IqpfBGsALqc&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt&index=2&t=0s

## Video 1
### overview
a quick descripton of what the vieods are

## Viedo 2
### getting started
* npm init -y
* npm install --save express body-parser cors ejs
* while that installs var express = require('express'); var bodyParse = request('body-parse'); var path = require('path'); var cors = require('cors'); var app = express(); app.use(bodyParser()); app.use(cors()); app.set('views', path.join(_dirname, 'views')); app.set('view engine', 'ejs');
* path is a core moduel of node. takes two paths and joins them
* file called ejs and one foulder called views
* app.listen(8000, function(){console.log('listening');}
* app.get('/', function(request,response) {response.render('index)});

## Video 3 
### injecting values into views
* render takes view, object and callback
in response.render('index',{
foo: 'bar'
* put opening ejs tag foo closing ejs tag in index.ejs
* in terminal do nodemon to check to make sure it is working

## Viedo 4
### For Loops and Arrays
* start with an array
* can turn the array into a list
* using the opening esl tag in html putting for(var person of people) closing esl tag
* then inbetween the ul/ol tags you will input another set of opening and closing esl tags to sandwhich the li tags
* make sure that the li tag itself has an opening and closing esl tag aka all the esl tags

## Video 5
### if/else statment
* in html get opening esl tag and a closing tag
* between the tags do if(person.name === 'dave'{
* set the } in its own set of opening esl and closing esl tags where you want the function to end
* make sure to have an else

## Video 6
### layouts
* make a file called layout.ejs
* not native to express
* add by doing an npm install ---save express-ejs-layout
* on server.js add var expressLayouts = require('express-ejs-layouts');
* app.use(expressLayouts);
* in html you can but and opening and closing esl tag with a - body inside that will give us access to the html file. we can input and edit it this way
