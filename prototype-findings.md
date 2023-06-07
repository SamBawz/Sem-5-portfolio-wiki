## Introduction
During the define phase I identified three interesting JavaScript tools that I decided to test for viability in the development phase. These were Vue, Minze and Lit. The tests included a number of components using different techniques and functionalities. This document describes my final findings after integrating the tools into CakePHP 2 (the framework on which Wink is built) prototypes.

All prototypes were different branches of my Github repository that can be found [here](https://github.com/SamBawz/cakephp2-base-template). Or if you want to directly look at a specific branch:
- [Symbiote](https://github.com/SamBawz/cakephp2-base-template/tree/symbiote)
- [Lit](https://github.com/SamBawz/cakephp2-base-template/tree/lit)
- [Minze](https://github.com/SamBawz/cakephp2-base-template/tree/minze)
- [React](https://github.com/SamBawz/cakephp2-base-template/tree/react)


## Research questions involved
- "How might Eyetractive incorporate this JavaScript tool in the current workflow?"
- "What knowledge is required to use the chosen tool at a basic level?"
- "Do the functionalities of the chosen tool solve the defined problems?"

## Research methods included
- <img src="uploads/f57536d5f9a07c0fd4869c747f3ad5b0/logo-stepping-stones.png" width="20"/> Prototype
- <img src="uploads/a54fd81bc1961bef846c2c192a7863f7/logo-lab.png" width="20"/> Field trial

## Conclusions
All findings considered, there is a pretty clear winner; Lit.

Frameworks of any kind do not seem to be an option. The amount of work that would be required to completely restructure Wink across all installations is not worth it given how effective and simple the other solutions are. Frameworks remain an option if more functionality is required in the future, but at that point I would recommend either creating a completely new version of Wink or using specific React modules. 

Although React supports integration into existing projects, it is clearly not built for it. It requires more work to install, more lines of code to write, and uses a confusing structure where you essentially have several React projects bundled together. The only benefit it provides is an easier way to send data to parent components, which improves the reactivity of the user interface. However, in previous research I have concluded that reactivity is not a priority as CakePHP can already handle most of it. React can only be considered if Wink needs more front-end functionality in the future, in which case it can still be installed as Minze and Lit work cross-library.

Minze was my first choice because of its clear syntax and documentation. However, the lack of functionality to render components directly as children is a major drawback. Wink makes extensive use of Bootstrap classes and CakePHP to generate content and styling. The problem analysis even describes how global styling proves problematic and how components can help to make it easier to make styling changes across multiple Wink views and installations. Slots without the use of Bootstrap classes is essentially not an option, and for this reason Lit is clearly the better choice.

## The result
The PDF can be found [here](https://www.sambawz.nl/semester-5/project/Prototyping-results.pdf).