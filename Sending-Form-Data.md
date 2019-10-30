# Sending Form Data
https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data

## Where does the data go?
### about client/server architecture
the client is usually a web browser and the server is usually a web server such as Apache, Nginx, IIS, or Tomcat.
### On the client side
the HTML helps with the HTTP that sends the request
There will be a form in HTML that should have an action and a method atrribute.
## The action attribute
this defines where the data gets sent 
Must be a vaild URL
if there is no URL then the data will be sent to the URL of the page containing the form
## The method attribute
this defines how data is sent