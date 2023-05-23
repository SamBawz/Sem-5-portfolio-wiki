## Introduction
One of the final products of euPrevent was the creation of a website where the user could select parts of a training module to be included in a PDF. The PDF will then be generated based on the users choices. This was one of the more complicated products and required me to use a CakePHP plugin to convert a standard HTML page into a PDF.

Because this project was made within a Wink installation, I consider it to be relevant research for my overall internship project. This project provided me with insight as to how Wink functions during the develop phase. This information would later be used to determine which tools would be used in prototypes.

## The process
To fulfill this assignment, I needed to create a model, two views and a controller (CakePHP separates a website's logic into these components).

My model consisted of an array of 'chapter' objects with properties identifying them as either parent (chapters), normal (sub-chapters) or bibliographies. These values were needed to determine where they would appear on the page. A subchapter is always contained in a chapter, and some chapters contain a bibliography at the end. 

`(Note: Usually you use a database table as a model, but this isn't a product that's going to need to change in the future. That's why a hardcoded array will do for now.)`

I then needed to use CakePHP's form helpers to automatically generate a form from the model inside the view. When the user submits this form, the controller takes over and translates the responses into a usable array. It then redirects the user to another view where the PDF is built. This view takes the necessary information from the controller and filters it into the desired structure. The styling is applied by a unique stylesheet and the CakePHP PDF plugin converts the HTML page into a PDF.

## The result
Click on the image below to see the webpage in action.

[![](uploads/e73efbffd9938b879b35f5cf52e7eb56/image.png)](https://youtu.be/73K4uphlFoo "euPrevent training module demo video")