## Introduction
The Wink Symbiote template was created to be delivered with the advice report and to give Eyetractive an example of how the chosen library could be used with their product, Wink. Due to the many technical obstacles, I ultimately decided to focus on the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report). My reasoning can also be found in this document.

## Research questions involved
- "How might Eyetractive incorporate this JavaScript tool in the current workflow?"
- "What knowledge is required to use the chosen tool at a basic level?"
- "Do the functionalities of the chosen tool solve the defined problems?"

## Research methods involved
- <img src="uploads/f89ce7b7ba8d92d048aeb5c0f4f1a2a3/logo-lab.png" width="20"/> Field trial
- <img src="uploads/a66f184d0e4adf75c2af6e91fc027be1/logo-stepping-stones.png" width="20"/> Prototype
- <img src="uploads/2c43f094ccf0fc43ca4aa505e7f2d580/logo-workshop.png" width="20"/> Proof of concept

## Swapping libraries
At first I used Lit to create the template project. Later, however, I found that Lit had some pitfalls that were hard to spot beforehand.

The biggest problem was that slots used the shadow DOM API, even though the documentation said that the shadow DOM was optional. This is partly true, as it is optional when creating components, but not when creating SLOT components. This meant that external styling, such as Winks bootstrap, would not apply to slot components. I tried some workarounds, but these either proved to be a performance drain on the library, or would make the workflow more complicated. You can read more about this in the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report).

Another problem was that the slots were contained in an extra container element. None of the other libraries I found did this, so I was unaware of it. The extra container causes cascading styling to break because it is based on the hierarchy of elements. The worst thing about this problem is that there is no easy workaround.

In the end, I decided to use another library instead. The library is called symbiote and it was the only one I could find that met the specific requirements Wink had. It also has its own downsides however, which can be found in the [advice report](https://git.fhict.nl/I479233/semester-5-portfolio/-/wikis/advice-report).

<img src="uploads/aa1dc0292d4f86ab740dc4fce8ff9a65/lit-logo.svg" height="75"/>  ---->  <img src="uploads/5a16b3d99547233404cc121759b7470a/symbiote-logo.svg" height="75"/>

## Screenshots
As this project was created in an environment provided by Eyetractive, and is also created in their main product, it is not possible for me to link to a repository or include a project download. I can however, show some screenshots of the results.

<details><summary>Lit components</summary>

![lit_dropdown_element](uploads/b5256de63d90bbdda0a6764dab6407d6/lit_dropdown_element.png)
`This component replaces a typical bootstrap dropdown button`

![lit_dropdown_html](uploads/93019df93448d916962d9401d4345553/lit_dropdown_html.png)
`The HTML looks like this and is a simplified version of the above code. `

![lit_link_button_html](uploads/f1bb8a5958967492774e758a0bb4ccdc/lit_link_button_html.png)
`Another example where a link button component is used to simplify the frontend.`

![lit_link_button_js](uploads/874550a2e814985a4ba44df9e261e1a6/lit_link_button_js.png)
`This is how the link button custom component is initialized from a JavaScript file`

![lit_dropdown_loading](uploads/926fa6f5b11f374a2945f781d7060d03/lit_dropdown_loading.png)
`The problem with this approach however, is that the components takes longer to load.`

![lit_card](uploads/7657ecf10e7e696ef82e608af7e82a05/lit_card.png)
`Another problem with Lit are the extra containers that break down the cascading styling.`

![symbiote_card](uploads/4c60e7eb63d9a54579cd5ff1e697d843/symbiote_card.png)
`The same card made with Symbiote, which doesn't have this issue.`
</details>

<details><summary>Symbiote components</summary>

![symbiote_card](uploads/9276046021916402cdc10719e5dae8d1/symbiote_card.png)
`Symbiote components do not require as many workarounds as Lit did. Here is a Symbiote slot component that automatically applies the styling for card.`

![symbiote_card_html](uploads/955cd5d936177eb520335633bcc86cae/symbiote_card_html.png)
`The simplified HTML looks like this. Notice that no Bootstrap classes are required. These are automatically applied.`

![symbiote_modal_element](uploads/62f7560a693c2b17a4a3162adcd86383/symbiote_modal_element.png)
`A modal made with Symbiote.`

![symbiote_model_html](uploads/819b4b123b5cbbfaf541808d056e4001/symbiote_model_html.png)
`The modals HTML looks like this and is a simplified version of the above code.`

![symbiote_modal_js](uploads/e1001f58bd89b6cf5f0398413ed9a463/symbiote_modal_js.png)
`The modals is initialized in JavaScript like this.`

![full_page_modal_glitch](uploads/468f8d4a50d34537fc62374b1c875a1e/full_page_modal_glitch.png)
`Just like Lit however, there is a big issue where the time it take for components to initialize can cause flickers of HTML without styling. The modal especially, is problematic, as it covers the whole screen.`

![full_page](uploads/6625df68ff39d2f4de0b011e28fc3867/full_page.png)
`This is what the page is supposed to look like.`

</details>