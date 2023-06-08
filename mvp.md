## Introduction
The Wink Symbiote template was created to be delivered with the advice report and to give Eyetractive an example of how the chosen library could be used with their product, Wink. Due to the many technical obstacles, I decided to partially abandon this product and focus on the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report). My reasoning can also be found in this document.


## Swapping libraries
At first I used Lit to create the template project. Later, however, I found that Lit had some pitfalls that were hard to spot beforehand.

The biggest problem was that slots used the shadow DOM API, even though the documentation said that the shadow DOM was optional. This is partly true, as it is optional when creating components, but not when creating SLOT components. This meant that external styling, such as Winks bootstrap, would not apply to slot components. I tried some workarounds, but these either proved to be a performance drain on the library, or would make the workflow more complicated. You can read more about this in the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report).

Another problem was that the slots were contained in an extra container element. None of the other libraries I found did this, so I was unaware of it. The extra container causes cascading styling to break because it is based on the hierarchy of elements. The worst thing about this problem is that there is no easy workaround.

In the end, I decided to use another library instead. The library is called symbiote and it was the only one I could find that met the specific requirements Wink had. It also has its own downsides however, which can be found in the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report).

<img src="uploads/aa1dc0292d4f86ab740dc4fce8ff9a65/lit-logo.svg" height="75"/>  ---->  <img src="uploads/5a16b3d99547233404cc121759b7470a/symbiote-logo.svg" height="75"/>

## Screenshots
As this project was created in an environment provided by Eyetractive, and is also created in their main product, it is not possible for me to link to a repository or include a project download. I can however, show some screenshots of the results.

##### Lit component example

##### Symbiote component example