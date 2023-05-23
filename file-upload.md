## Introduction
ODS vitaal is an organisation that aims to help companies keep their employees healthy by organising activities and raising awareness. They often organise events where a route or a GPX-file (containing geographical data) is required. For this reason they asked Eyetractive to add a functionality to their website where they could upload a GPX file and receive a download link. Wink is a custom content management system that could easily be modified to cover such functionality and my mentor thought this would be a perfect project to introduce me to working with Wink.

As this project was carried out within a Wink installation, I consider it to be relevant research for my overall internship project. This project gave me an insight into how Wink works during the develop phase. This information would later be used to determine which tools would be used in prototypes.

## The process 

Because I had never worked with Wink before, I had to learn how to work with its main framework first. This is CakePHP version 2. A project built with CakePHP 2 can look quite convoluted to the naked eye, as each page is basically split up in three different files. These files are models, views and controllers. Luckily, I already understood how this structure functions for I had come across MVC models in my research. A lot of front-end frameworks try to recreate the same structure.

In the model, I had to define a connection to the uploaded files database table. CakePHP then automatically makes up a model object with the right fields. I also had to define some functions that would occur before and after saving a model. An example of this was the hashing function. Before a model (or GPX-file) would be saved to the database, a function would first hash the url to be a semi-random string. This was to prevent users from downloading files that were not the one they clicked on by adjusting an id in the URL or slug.

The controller then accessed the models data and sent it to the view. A controller can almost be seen as a bridge between the model and the view. Whenever a user posts data to a view (through either the URL or form posts/gets) a function in the controller will be called to process the submitted data. I used functions like these to process the users field inputs, like the name of the GPX-file. According to CakePHP's [documentation](https://book.cakephp.org/2/en/controllers.html), a controller should be kept fairly thin with most logic existing in the model. This was not always the case in Wink however. 

In the view I had to use form helpers to automatically generate a form out of the models properties. I also had to use some Wink exclusieve functionalities to generate a modal using AJAX calls to fill its content.

## The results
Click on the image below to see the webpage in action.

[![](uploads/d2dd7f848851f9f01987229da38b47db/image.png)](https://youtu.be/NlXezSxU9QU "GPX file upload demo video")