## Introduction
ODS vitaal is an organisation that aims to help companies keep their employees healthy by organising activities and raising awareness. They often organise events where a route or a GPX-file (containing geographical data) is required. For this reason they asked Eyetractive to add a functionality to their website where they could upload a GPX file and receive a download link. Wink is a custom content management system that could easily be modified to cover such functionality and my mentor thought this would be a perfect project to introduce me to working with Wink.

As this project was carried out within a Wink installation, I consider it to be relevant research for my overall internship project. This project gave me an insight into how Wink works during the develop phase. This information would later be used to determine which tools would be used in prototypes.

## The process 

As I had never worked with Wink before, I had to learn how to work with the main framework. This is CakePHP version 2. A project built with CakePHP 2 can look quite convoluted to the naked eye, as each page is basically split into three different files. These files are models, views and controllers. Luckily, I already understood how this structure worked as I had come across MVC models in my research. Many front-end frameworks try to replicate the same structure.

In the model, I needed to define a connection to the database table for uploaded files. CakePHP then automatically creates a model object with the correct fields. I also had to define some functions that would occur before and after a model was saved. An example of this was the hash function. Before a model (or GPX file) was saved to the database, a function would first hash the URL to a semi-random string. This was to prevent users from downloading files that were not the ones they clicked on by setting an id in the URL or slug.

The controller then accessed the model data and sent it to the view. A controller can be thought of as a bridge between the model and the view. Whenever a user submits data to a view (either through the URL or the posts/gets form), a function in the controller is called to process the submitted data. I used functions like this to process the user's field input, such as the name of the GPX file. According to CakePHP's [documentation](https://book.cakephp.org/2/en/controllers.html), a controller should be kept fairly thin, with most logic existing in the model. However, this was not always the case in Wink.  

In the view I had to use form helpers to automatically generate a form from the model properties. I also had to use some Wink exclusive functionality to generate a modal using AJAX calls to fill its content. 

The download URL was a completely separate view with it's own controller. This controller used the hashed part of the URL to look up the relevant GPX file in the database before presenting it to the user and redirecting them back to the page they were on.

## The results
Click on the image below to see the webpage in action.

[![](uploads/d2dd7f848851f9f01987229da38b47db/image.png)](https://youtu.be/NlXezSxU9QU "GPX file upload demo video")