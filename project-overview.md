# Includeer links naar andere wiki paginas!
# Uitleg wat de dd fases zijn

## Research questions 

## Summary of the process

### Discover phase

The discovery phase was divided into two important categories. Firstly, I needed to educate myself on the current JavaScript landscape so that I could provide an informed opinion on the best way forward. Secondly, I needed to familiarize myself with my clients and the inner workings of Eyertractives' workflow so that I could provide personalized advice that is relevant to their situation.

##### Educating myself on the JavasScript landscape

To answer the research question "How do popular JavaScript tools work and what are their technical differences?" and to build an informed basis for future decisions, I conducted a literature study. This study explores topics such as the definition of a JavaScript tool and common web development jargon. In it, I briefly compare some of the features of popular frameworks before concluding that most frameworks are capable of providing the same services, but differ in more technical aspects. A more detailed comparison is made in the trend analysis.

Following the literature study, I conducted a trend analysis to answer the research questions "What does the JavaScript landscape currently look like?" and "What tools are currently popular and why?". This study also included a design pattern search, as I looked for the best context for overlapping solutions, and a public survey to validate my findings against public opinion. 

I've drawn several interesting conclusions in the trend analysis, but the most important would be that popularity is the biggest factor when it comes to how successful an open source framework might become. When a tool gets big enough, it enters a kind of feedback loop where its user base ensures that it continues to be used and developed. The optimization or speed of a framework, on the other hand, is the least important factor for most people. After all, major frameworks usually offer the same functionality, and most projects are not large enough for developers to care about marginal speed differences. 

##### Familiarizing myself with the clients and their software platform

To answer the research question "What are Eyetractives' preferences and experiences when it comes to writing code", I conducted a short open-ended survey. I chose to do this through a survey to give each participant enough time to think about their answers, as some questions required participants to look up specific information beforehand. In these cases, I provided a link to a source that could be used. In this survey, I ask questions about the participants' technical background, their programming preferences, and their perceived difficulties when developing in a Wink installation. The results were discussed and used in both the problem definition and the list of recommended tools.

To familiarize myself with Wink, find any complications that weren't in the original brief, and answer the questions "What is Wink used for, how does it work and what are its shortcomings?", I used the "day in the life" method of shadowing developers working on Wink installations. I've also worked on a Wink installation myself. This involved creating a user interface to upload files to the server, after which the user receives a hashed download link. The results of these endeavours were used to determine the scope of the project in the problem definition.

### Define phase

The define phase was mainly about processing the conclusions from the discover phase. I also created a problem tree to better understand the relationships between the identified problems. All this was done in order to define a clear scope and goal for the project. The results can be found within the problem definition document. The following research questions were answered in this step: "What are the problems that this project needs to solve? ", "What are the risks of the identified problems? What will happen if they are ignored?" and "What are the pros and cons of integrating a new JavaScript tool into the current workflow?".

### Develop phase

I started the development phase by deciding on the tools I would explore by making prototypes. First I made a short summary of my previous research and then I made a pitch in the form of a list of recommended tools. In this document I described our options, their advantages and disadvantages, and my final conclusion on which tools I found most valuable in the current context. This answered the research question "What JavaScript tool will comparably fit Eyetractives' needs, expertise, preferences and current workflow the most?". By discussing my suggested options, we eventually reached a consensus that I would explore the following tools in the penultimate phase: Minze, Lit and Vue.

The next step was to start field testing the chosen tools. I quickly found that integrating a large framework like Vue into an existing CakePHP 2 project was not practical as it would require a major overhaul of the project structure. This newfound information eventually led me to choose React instead. I described these findings in the prototyping results document. After discussing them with the stakeholders, we finally chose Lit as the tool I would use to create the MVP/Wink-template in the last phase.

### Deliver phase

At this stage, the original scope and goal of the project began to shift. To answer the question "How might Eyetractive incorporate this JavaScript tool in the current workflow?" and "Do the functionalities of the chosen tool solve the defined problems?", I started to develop a **Lit template** within an empty Wink project, which could later be used by Eyetractive to quickly and easily adopt the library. During the development of this product, however, I encountered many obstacles, as obscure technicalities prevented me from using the library effectively. I tried many different workarounds, but eventually concluded that this would complicate the workflow too much (which was one of the stated side effects I wanted to avoid).

In order to still reach a satisfying conclusion, I contacted my stakeholders and explained the situation. Together we decided that it would be best for me to focus my attention on the advice report and provide a thorough document for them to consult in the future. Before I started working on this document, I used the technical knowledge I had gathered to look for a final alternative, which I included in the advice report. I also included the workarounds for the obstacles I encountered, so that I could still partially answer the earlier stated research questions and "What knowledge is required to use the chosen tool at a basic level?".

## Answer to the main research question "How can the use of JavaScript add-ons improve the current front-end workflow of Eyetractive?"

To answer this question, I used the conclusions from all the sub-questions, as well as what I had learned from the last meeting with the stakeholders. In this meeting we discussed the obstacles I had encountered and possible ways forward.

To put it bluntly, there are currently no substantial JavaScript add-ons that are structured in such a way that Wink can easily accommodate them and at the same time provide a meaningful benefit to the current workflow. Without going into the technical details (which can be read in the advice report), both component-based libraries and frameworks fall short when added retrospectively to an existing project. Component-based libraries also have the problem of requiring hard-to-find functionality to work in the specific environment in which Wink is built. This refers to Wink's document orientated structure and the way Eyetractive currently works on live development servers. 

However, there are options (which I won't recommend, but can suggest). In terms of libraries, both Stencil and Symbiote add functional custom components that can be used to centralise code, make the workflow easier for new developers, and make it easier to maintain the product as it grows in the future. The problems are that Symbiote doesn't perform fast enough, which is detrimental to the user experience, and Stencil requires an extra step in the workflow, which slows down and complicates development. In terms of frameworks, I have recommended both Vue and React as possible future additions if Wink is ever rebuilt using a different technology stack. These frameworks were chosen based on the
conclusions of the trend analysis and the fact that the identified preferences matched the values of React and Vue. There are some technical differences between the two, but these have been clarified in the advice report.

