# Build guides with AI

When building new guides we all feel the 'cold-start' problem! It feels quite difficult to figure out what content to put in the guide.

With your AI guide builder you just no longer need to come up with the content from scratch. Currently, there are 2 inputs that can be used to build a guide.

1. A help center article about getting started or learning a specific feature
2. A transcript from a video where you walk a new customer through onboarding or through a new feature.

## How to use the AI guide builder

1. Go to the guide library and create a new Onboarding checklist
2. Instead of adding or creating a step group for your guide, choose the option to 'Generate my guide!'

[![](https://downloads.intercomcdn.com/i/o/784725063/dc2ca752273e9e4ac9dc4b60/Screen+Shot+2023-07-13+at+3.23.05+PM.png)](https://downloads.intercomcdn.com/i/o/784725063/dc2ca752273e9e4ac9dc4b60/Screen+Shot+2023-07-13+at+3.23.05+PM.png) 3. Then select which input you would like to use and paste in the transcript or the link for a help article 4. After pressing 'Generate', wait ~30 seconds for guide content to be created. 5. We recommend reading through the content and editing as needed. It is always easier to edit than to create from scratch!

**Our GPT guide created has been trained on onboarding guide best practices to ensure the structure and amount of content is optimized.**

Stay-tuned for more AI features.

**Please note:**

- Any data you use to build your guides via the ChatGPT API in Bento, will not be used to train their modals.
- Read ChatGPTs statement on API security and privacy
  [here](https://openai.com/api-data-privacy)

# Everboarding home

One of the powerful things you can do with Bento is what happens
_after_
a user has completed their onboarding guide. Sure, the onboarding guide can disappear, but you can also continue to use the embed to build a journey for everboarding.

_This is an example of a customized "Everboarding home" when embedded inline👇_

[![](https://downloads.intercomcdn.com/i/o/685557743/c5d5f17ead3cafafacedf6a2/All+guides.png)](https://downloads.intercomcdn.com/i/o/685557743/c5d5f17ead3cafafacedf6a2/All+guides.png)

_In the sidebar it looks like this 👇_

[![](https://downloads.intercomcdn.com/i/o/685558364/a03af3b04b2fb93c65990f2e/All+guides+sidebar.png)](https://downloads.intercomcdn.com/i/o/685558364/a03af3b04b2fb93c65990f2e/All+guides+sidebar.png)

**The page has 3 sections, each of which you can name:**

1. Active guides
2. Previous guides
3. Previous announcements

To customize the titles and even use dynamic attributes to create the 👋 Welcome back, Emily title, head to
[Styles](https://everboarding.trybento.co/styles?anchor=allGuidesPage)
. Within the Bento admin UI, this is referred to as "All Guides".

## What kinds of guides appear in each section?

### Active guides

- Onboarding guides that are currently in progress
- Any feature announcements that were "saved for later"
- If a user only has a single onboarding guide, then they won't see this "Everboarding home" because there's nothing else to access!

### Previous guides

- Onboarding guides that are completed

### Previous announcements

- Announcement modals which were dismissed or completed

## What if I don't want this view?

[![](https://downloads.intercomcdn.com/i/o/685560230/8f244ce1a9a7943a72e05b77/Screen+Shot+2023-03-06+at+9.33.42+PM.png)](https://downloads.intercomcdn.com/i/o/685560230/8f244ce1a9a7943a72e05b77/Screen+Shot+2023-03-06+at+9.33.42+PM.png)

**Inline embed**

- You can choose to hide this view if the user has no active guides.

**Sidebar**

- You can choose to hide the sidebar based on a
  [granular set of controls](https://help.trybento.co/en/articles/6866197-sidebar-toggle-styles-and-visibility)
- Whenever the sidebar is available, and the user has at least 1 previous guide or announcement, they'll be able to access this view by clicking the back arrow

# Embedded cards & empty states

Traditional user onboarding relies on pop-ups: a tooltip here and a modal there and very quickly, your app can feel like a chorus of voices competing for attention. Meanwhile, new users are confronted with completely empty pages that don't help or motivate them to take action.

Bento allows you to embed components, ranging from full-page onboarding guides to bite-sized contextual guides, directly into a webpage.

## Here's an example of a carousel that offers actionable inspiration

[![](https://downloads.intercomcdn.com/i/o/601277583/3bc8b0a0e5a70988131ba8e4/Wide+layout.png)](https://downloads.intercomcdn.com/i/o/601277583/3bc8b0a0e5a70988131ba8e4/Wide+layout.png)

## Or a card that provides context and motivation

[![](https://downloads.intercomcdn.com/i/o/601277754/4a60f5511bdd696fbbbba45b/Narrow+card.png)](https://downloads.intercomcdn.com/i/o/601277754/4a60f5511bdd696fbbbba45b/Narrow+card.png)

**Or a banner that handles an empty state**

[![](https://downloads.intercomcdn.com/i/o/601939957/4448c95ea650859f94e06ceb/Wide+banner.png)](https://downloads.intercomcdn.com/i/o/601939957/4448c95ea650859f94e06ceb/Wide+banner.png)

# Popular use-cases:

1. Empty state
2. Inspiration
3. Key information not to be dismissed or hidden

# Create your embedded guide:

Like all Bento guides, your path to creating one starts in your Library, behind the "Create New" button.

After you select "Contextual guide" you'll be able to pick your layout:

[![](https://downloads.intercomcdn.com/i/o/841441615/23877f884f8222fae653f3a0/Screen+Shot+2023-09-28+at+4.17.26+PM.png)](https://downloads.intercomcdn.com/i/o/841441615/23877f884f8222fae653f3a0/Screen+Shot+2023-09-28+at+4.17.26+PM.png)

You can create manually where you will be asked to place the guide in your product and add content.

Or you
[can create one with AI](https://help.trybento.co/en/articles/8126004-build-guides-with-ai)
using a help article, just walking through your product or loom transcript to create set of steps. (Recommend giving this a try, it is so cool!)

After you're done placing and customizing the component, you'll be taken back into Bento to build content.
**This way, non-technical users can easily adapt content without worrying about CSS!**

**Customizations:**

- [Targeting](https://help.trybento.co/en/articles/6428196-targeting-segmentation)
  (who gets it)
- Priority (though inline guides always show to any user who qualifies)
- [Launch window](https://help.trybento.co/en/articles/6213880-guide-launch-duration)
  (if you want to set and forget)

**Watch-outs:**

- You cannot embed a Bento guide
  _in_
  an iframe on your page. Otherwise, it can be placed anywhere, for example on your homepage or dashboard.
- Bento's components are designed to be responsive for web.

# Visual tags

## Welcome to Bento's visual tags!

[![](https://downloads.intercomcdn.com/i/o/444315611/fc48d618754f9a03bc58f08f/visualtag_zoomedin.gif)](https://downloads.intercomcdn.com/i/o/444315611/fc48d618754f9a03bc58f08f/visualtag_zoomedin.gif)

**Visual tags**
(they can be hotspots, pills, dots and labels, etc) are a gentle way of reminding users to come back to their guide. They can be added to any page in your app (or in a navigation item that shows up across pages). And you can add many, knowing that a user will only see the tags for steps related to their
_current guide._

## How it’s different:

Unlike pop-up tool-tips, Bento’s visual tags allow the user to

1. **Opt-in**
2. **Track progress**
   within their guide
3. **Come back to it later**
   without fear of that step simply disappearing because it was seen once.

---

## ✨ Setting up tags for checklist steps

[![](https://downloads.intercomcdn.com/i/o/841444174/79a464c06291db3e5dc7c969/Screen+Shot+2023-09-28+at+4.20.59+PM.png)](https://downloads.intercomcdn.com/i/o/841444174/79a464c06291db3e5dc7c969/Screen+Shot+2023-09-28+at+4.20.59+PM.png)

- In your
  [Guide templates](https://everboarding.trybento.co/library?tab=guides)
  , find the step you want to add a visual tag to.
- In the step setting, choose "Add" to the visual tag.
- Clicking on this launches the tag editor experience which starts with entering your app’s URL.

  - If the tag editor doesn’t show up, it’s probably because you haven’t updated your Content Security Policy to allow Bento to launch the experience. Go ahead and ask any engineer to help with this, along with instructions here.
  - Alternatively, make sure you are using a URL that has the Bento snippet installed. For example, if the snippet is installed in staging, use your app staging URL, and the same for production.

**_Notes:_**

- **Visual tags must be added in the guide template NOT the step group**
- You can decide if the visual tags should always show up or just when your users are on the relevant step. Go to styles > visual tags to adjust this setting.

[![](https://downloads.intercomcdn.com/i/o/841444776/657a297c0d623848d8a7161f/Screen+Shot+2023-09-28+at+4.21.52+PM.png)](https://downloads.intercomcdn.com/i/o/841444776/657a297c0d623848d8a7161f/Screen+Shot+2023-09-28+at+4.21.52+PM.png)

## Setting up tags for contextual guides

If you are adding a visual tag to a contextual guide you will also use the visual tag editor, but find the setting within the Targeting sub-tab

[![](https://downloads.intercomcdn.com/i/o/841445448/64cdcc3388abe1f241e40f8e/Screen+Shot+2023-09-28+at+4.23.34+PM.png)](https://downloads.intercomcdn.com/i/o/841445448/64cdcc3388abe1f241e40f8e/Screen+Shot+2023-09-28+at+4.23.34+PM.png)

---

## 🎨 Customizing tags

[![](https://downloads.intercomcdn.com/i/o/446785646/553ee711dee1f9d216de4c78/Tagbuilder.gif)](https://downloads.intercomcdn.com/i/o/446785646/553ee711dee1f9d216de4c78/Tagbuilder.gif)

- Navigate to the correct page and click “
  **Start Design**
  ” in the menu bar at the bottom of the editor experience.
- Hover around and select the element you wish to append a tag to. Once selected, you’ll be able to choose from different visual styles, and tweak the placement of the tag and the tooltip which shows on hover
- Save to link the tag to the guide
- When you launch the guide the visual tag will automatically be published.

### Customizing visual tags

Each visual tag can be further customized.

- For dots, you can control the level of pulsing (on the org level). This allows you to have a faster (more obvious) or slower (more discrete) beacon on the screen.
- When building guides, you can also control the text in the visual tag. Choose the badge that says New, and change the text to be whatever you want. This is only available on the growth plan so let us know if you are interested in trying it.

[![](https://downloads.intercomcdn.com/i/o/795544471/aa4443d618d34098a27b5e9a/badge+text.png)](https://downloads.intercomcdn.com/i/o/795544471/aa4443d618d34098a27b5e9a/badge+text.png)

**Watch-outs:**

- You cannot embed a Bento guide
  _in_
  an iframe on your page. Otherwise, it can be placed anywhere, for example on your homepage or dashboard.
- Bento's components are designed to be responsive for web.

# Launch guide CTA

For a user interacting with an onboarding guide, announcement modal, or tooltip, you can now launch a new guide based on their interactions.

## Launch a guide from a CTA

You can trigger a new guide (e.g. a flow) to launch from the call-to-action button of another guide (e.g. an onboarding guide)

If you only want the guide to be accessed via CTA click,
**do not auto-launch the guide (i.e., do not set it live).**

- When the CTA is pressed it will automatically 'launch' the guide
- You also don't need to set an audience. The audience will be whichever users click the CTA.

[![](https://downloads.intercomcdn.com/i/o/841449143/12fcb5eb224c8edd6f1f44d7/Screen+Shot+2023-09-28+at+4.29.02+PM.png)](https://downloads.intercomcdn.com/i/o/841449143/12fcb5eb224c8edd6f1f44d7/Screen+Shot+2023-09-28+at+4.29.02+PM.png)

## Launch rules for the guide

[![](https://downloads.intercomcdn.com/i/o/969049171/587a028c6576ca5a16e2fcb2/Screenshot+2024-02-20+at+2_44_29%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/969049171/587a028c6576ca5a16e2fcb2/Screenshot+2024-02-20+at+2_44_29%E2%80%AFPM.png)

Once you've connected a guide to launch via another, the parent guide will show up in the child guide's "By other guides" section.

Unless you want this guide to be triggered by multiple cases, you don't need to separately launch from here.

## Some examples of use cases

### How to create a product walk-through from an onboarding checklist

1. Create the guides you want to link. For example, an onboarding checklist guide and a tool tip that highlights a certain element
2. For the first guide in the sequence (likely the onboarding checklist)
   [customize your CTA](https://help.trybento.co/en/articles/6732994-customizing-guide-ctas-calls-to-action-buttons)
   to be "Launch a guide" and change the text of the CTA
3. From the menu modal choose your newly created tooltip as the "Destination guide"
4. When ready, launch the first guide in the sequence (the onboarding checklist) and when your users click the CTA it will automatically launch the new tooltip

[![](https://downloads.intercomcdn.com/i/o/564212448/8276a6a5f994ead833c8fcf5/Screen+Recording+2022-08-16+at+04.27.45+PM.gif)](https://downloads.intercomcdn.com/i/o/564212448/8276a6a5f994ead833c8fcf5/Screen+Recording+2022-08-16+at+04.27.45+PM.gif)

**How to open a contextual guide from a tool tip**

1. Create the guides you want to link. For example, a tooltip behind a visual tag and a sidebar contextual guide
2. For the first guide in the sequence (likely the tooltip)
   [customize your step call to action (CTA)](https://help.trybento.co/en/articles/6732994-customizing-guide-ctas-calls-to-action-buttons)
   to be "Launch a guide" and change the text of the CTA
3. From the menu modal choose your newly created sidebar guide as the "Destination guide"
4. When ready, launch the first guide in the sequence (the tooltip) and when your users click the CTA it will automatically launch the new sidebar guide

**Note**: You cannot use this button to launch a guide if that guide is already set to auto-launch.

# Embedded video gallery

Create a video gallery component! This is great to show your users different case studies, examples, or how to user certain features in your product. Like all Bento guides you can tailor the location and audience as you would like.

[![](https://downloads.intercomcdn.com/i/o/696790602/4800355abb88b8b564930305/Video+gallery.jpg)](https://downloads.intercomcdn.com/i/o/696790602/4800355abb88b8b564930305/Video+gallery.jpg)

Setting this up is extremely easy. Head to the guide library in Bento and as always,
**Create New**
and then select contextual guide and video gallery

[![](https://downloads.intercomcdn.com/i/o/841452797/cf1f3962fce047eea24c6039/Screen+Shot+2023-09-28+at+4.17.26+PM.png)](https://downloads.intercomcdn.com/i/o/841452797/cf1f3962fce047eea24c6039/Screen+Shot+2023-09-28+at+4.17.26+PM.png)

You will go through the typical Bento experience to decide where in your app you want the video gallery to live. Remember, you need the Bento snippet installed to be able to place experiences in your app.

Then go on to build the video gallery. You can add as little or as many videos as you would like.

[![](https://downloads.intercomcdn.com/i/o/696792517/48d429d03b606fac91409c69/Screen+Shot+2023-03-22+at+1.57.33+PM.png)](https://downloads.intercomcdn.com/i/o/696792517/48d429d03b606fac91409c69/Screen+Shot+2023-03-22+at+1.57.33+PM.png)

**Notes:**

- Video ratio will always be 16:9
- If the height of the container you are placing the video gallery into is not fixed, the height should grow as the width does to maintain the ratio
- All branding is controlled by you. You can brand your videos on various video players (youtube or vimeo)

**Watch-outs**

- Ensure your engineers update your CSP policies to allow videos from different sources to load
- Be sure the URL of the video is correct so that it loads correctly
- We don't show internal or private videos so ensure the URLs are for public videos

# Contextual guides

At Bento, we believe the best product experiences speak for themselves. But the reality of b2b SaaS means we need to help users navigate complexity.

Bento's contextual guides allow non-engineers to create & manage in-app help & side-quests, while allowing users to track their own progress. Let's take a look:

[![](https://downloads.intercomcdn.com/i/o/469620372/694c03d3b494bb5ad85211f7/contextualguide.gif)](https://downloads.intercomcdn.com/i/o/469620372/694c03d3b494bb5ad85211f7/contextualguide.gif)

Here in Payday, a user can click on a guide icon to see a contextual guide. All of this is built in Bento, where content can be updated live.

## How to create a contextual guide

[![](https://downloads.intercomcdn.com/i/o/794516706/ae4730cba8bd2b5d536631d8/Screen+Shot+2023-07-27+at+10.24.33+AM.png)](https://downloads.intercomcdn.com/i/o/794516706/ae4730cba8bd2b5d536631d8/Screen+Shot+2023-07-27+at+10.24.33+AM.png)

Like any guide, select the type after clicking create new in the guide library. By default, contextual guides are 1 per user, but you can change the scope to an "account" guide in Guide targeting later, if only 1 user per account/customer needs to take action or know about the functionality.

[![](https://downloads.intercomcdn.com/i/o/794517106/c1ccfef1d2d468de40d02572/Screen+Shot+2023-07-27+at+10.24.38+AM.png)](https://downloads.intercomcdn.com/i/o/794517106/c1ccfef1d2d468de40d02572/Screen+Shot+2023-07-27+at+10.24.38+AM.png)

Before getting to the guide builder you will be asked how you want the guide to be triggered. We recommend adding a visual tag so it's less obtrusive, and customers can opt in. You can change this in the 'Targeting' tab of the guide builder as well.

[Learn more about visual tags](https://help.trybento.co/en/articles/5839174-visual-tags)

# Flows: Product tours

With Bento you can easily create a product tour however, we hope you consider some of the more persistent ways of sharing information.

## How to make a product tour

To create a product tour first you need to have a clear sense of what each step in the tour will be and where in your app you want the tour to take you. Once you know this you are ready to build in Bento!

1. Create a flow in Bento, you can build with AI or manually

[![](https://downloads.intercomcdn.com/i/o/828981335/383d90581ba04d24fe6927f5/Screen+Shot+2023-09-12+at+4.10.51+PM.png)](https://downloads.intercomcdn.com/i/o/828981335/383d90581ba04d24fe6927f5/Screen+Shot+2023-09-12+at+4.10.51+PM.png)

### **Create manually**

1. Name your flow and enter our visual builder experience
2. Paste in the URL for where you want to add the tooltips, Bento should be installed at this URL already
3. 'Start design' and choose where you want our first tooltip to live. Control the style of the tooltip, location, and add in content for the tooltip directly from the builder experience.

[![](https://downloads.intercomcdn.com/i/o/828983957/5500852558c13aaf8414889f/Screen+Shot+2023-09-12+at+4.14.27+PM.png)](https://downloads.intercomcdn.com/i/o/828983957/5500852558c13aaf8414889f/Screen+Shot+2023-09-12+at+4.14.27+PM.png)

4. Save your first step and then choose the option to add another step to create a flow.

5. Repeat this for as many steps as you want in the flow

[![](https://downloads.intercomcdn.com/i/o/828984838/86e446b933a5e11b9a0f2018/Screen+Shot+2023-09-12+at+4.16.06+PM.png)](https://downloads.intercomcdn.com/i/o/828984838/86e446b933a5e11b9a0f2018/Screen+Shot+2023-09-12+at+4.16.06+PM.png)

**Once you are done building, you can press save and be taken back to Bento where you can further edit the style and content of the flow.**

Finally you can launch your guide to your user base.

### **Create with AI**

Check out this video of how to create a flow with AI (start at ~2min for a focus on product tours)

# Tooltips

To disperse little nuggets of information throughout your app, you can add a tooltip. You can either access them from a visual tag or highlight an element (while also greying out the background).

[![](https://downloads.intercomcdn.com/i/o/534327889/b25586c5497fa716358237cb/Screen+Shot+2022-06-22+at+10.12.59+AM.png)](https://downloads.intercomcdn.com/i/o/534327889/b25586c5497fa716358237cb/Screen+Shot+2022-06-22+at+10.12.59+AM.png)

This allows you to:

- Capture your user's attention with the (customizable) visual beacon
- Give them guidance at the right place without needing to use a full guide or announcement

## How to create a tooltip

- Navigate to the guide's library and hit "Create new"
- Choose Tooltip & Flows guide and hit "Next"
- Choose tooltip

[![](https://downloads.intercomcdn.com/i/o/841455939/db82b1fc436692c01ffb2c49/Screen+Shot+2023-09-28+at+4.40.11+PM.png)](https://downloads.intercomcdn.com/i/o/841455939/db82b1fc436692c01ffb2c49/Screen+Shot+2023-09-28+at+4.40.11+PM.png)

- Once you press next you will be asked for a URL of where you want the tooltip. It will open up the visual builder experience.

### Creating a visual tag

[![](https://downloads.intercomcdn.com/i/o/446785646/553ee711dee1f9d216de4c78/Tagbuilder.gif)](https://downloads.intercomcdn.com/i/o/446785646/553ee711dee1f9d216de4c78/Tagbuilder.gif)

- Enter the URL of where you want to create the visual tag in your app
- Navigate to the correct page and click “
  **Start Design**
  ” in the menu bar at the bottom of the editor experience.
- Hover around and select the element you wish to append a tag to. Once selected, you’ll be able to choose from different visual styles, and tweak the placement of the tag and the tooltip which shows on hover
- When you save, the tag will always save as a draft.

### Editing your tooltip

- Once your visual tag is created you can edit the content of your tooltip in our guide editor just like all other guides
- You can include text, videos, GIFs, and photo's in the body of the tooltip, and also customize your CTA (or remove it) as needed
- For a more accurate preview, you can view the tooltip and visual tag in your app by clicking "View in your app"

[![](https://downloads.intercomcdn.com/i/o/534323785/3f946ef278216c6200993965/Screen+Shot+2022-06-22+at+10.07.18+AM.png)](https://downloads.intercomcdn.com/i/o/534323785/3f946ef278216c6200993965/Screen+Shot+2022-06-22+at+10.07.18+AM.png)

### Triggering and designing your tooltip

You can control the size of your tooltip and how it shows up in the "Preview & Style" tab of your guide

- Hover on the tag requires the user to hover over the visual tag for the tooltip to display
- Page load will result in the tooltip popping open automatically when on the page where you placed your visual tag

**Watch-outs:**

- You cannot embed a Bento guide
  _in_
  an iframe on your page. Otherwise, it can be placed anywhere, for example on your homepage or dashboard.
- Bento's components are designed to be responsive for web.

# Input fields (AKA form fields)

Bento's vision is to enable you to build highly relevant and interactive activation experiences. Input fields are the latest way of streamlining all the touch-points that make up your customers' onboarding journey.

[![Example of Bento input fields for collecting user information and NPS scores, shown in a floating sidebar container format](https://downloads.intercomcdn.com/i/o/553535489/794d63cdeeeb2640efe1895f/Input+fields.png)](https://downloads.intercomcdn.com/i/o/553535489/794d63cdeeeb2640efe1895f/Input+fields.png)

## Where can you use input fields?

Input fields are available in guide components that have enough space to accommodate these interactive experiences. That means:

1. Checklist onboarding guides
2. Sidebar contextual guides
3. Announcement modals
4. Embedded cards and carousels
5. Tooltips

Basically, you can set a step to an "Input" type anywhere but in floating banners (because there'd be no space)!

## What kinds of inputs are available?

Bento supports 5 kinds of input fields, much like what you'd expect in a form:

1. **Short text**
   (maximum of 100 characters)
2. **Email**
   (with email validation)
3. **Paragraph text**
4. **Numbers**
5. **NPS**
   (paired with NPS-specific UI)
6. **Multiple choice**
   (drop down)

## Use-cases

### **Onboarding feedback**

- For example, add a final step to an onboarding guide that asks the user to tell you their favorite feature, and their biggest struggle during onboarding.

_An example of input fields added to an inline onboarding guide, Flat layout_

[![Example of Bento input fields, used for collecting feedback, shown in a Flat inline component](https://downloads.intercomcdn.com/i/o/553578389/7821499de3b47710b14b124f/Screen+Shot+2022-07-27+at+2.19.47+PM.png)](https://downloads.intercomcdn.com/i/o/553578389/7821499de3b47710b14b124f/Screen+Shot+2022-07-27+at+2.19.47+PM.png)

_An example of input fields added to an Announcement modal_

[![](https://downloads.intercomcdn.com/i/o/687977444/c536bc3343f0620fa3bf9707/input+in+modal.png)](https://downloads.intercomcdn.com/i/o/687977444/c536bc3343f0620fa3bf9707/input+in+modal.png)

### **Collect user information**

- Whether knowing the exact role they're in, the team they're on, or the name of another stakeholder to engage, Input Fields allow you to capture this information in a structured and repeatable way.

_An example of input fields in a contextual sidebar guide_

[![](https://downloads.intercomcdn.com/i/o/687976731/47400cea454935f2bdf77cc6/Screen+Shot+2023-03-09+at+5.32.33+PM.png)](https://downloads.intercomcdn.com/i/o/687976731/47400cea454935f2bdf77cc6/Screen+Shot+2023-03-09+at+5.32.33+PM.png)

## How to add them to a guide

Inputs are currently its own
**[Step Type](https://help.trybento.co/en/articles/5839168-step-types)**
. They are available in all checklists guides, modals, and tooltips.

[![example of adding input fields from within Bento's admin UI](https://downloads.intercomcdn.com/i/o/553578137/308d24b3dc53518b9268783c/Screen+Shot+2022-07-27+at+2.20.04+PM.png)](https://downloads.intercomcdn.com/i/o/553578137/308d24b3dc53518b9268783c/Screen+Shot+2022-07-27+at+2.20.04+PM.png)

You can add multiple inputs within the same step, and still pair it with step descriptions. However, you cannot add inputs to another step type like Branching.

## Collecting answers

### Slack

- If you have
  [Slack notifications](https://help.trybento.co/en/articles/5839161-setting-up-notifications)
  enabled, you'll get a feed of user inputs as they submit (and complete) the step.

### Email

- Answers will also be shared in Step completion notification emails

### CSV

[![](https://downloads.intercomcdn.com/i/o/841457190/efd7044145aefe8c783d6dcc/Screen+Shot+2023-09-28+at+4.42.19+PM.png)](https://downloads.intercomcdn.com/i/o/841457190/efd7044145aefe8c783d6dcc/Screen+Shot+2023-09-28+at+4.42.19+PM.png)

- You can download answers (along with information on who submitted it and when) by heading to the Analytics tab within a guide

### **Webhooks**

- You can subscribe to our webhooks to get answers to branching and input questions. This is a standard plan feature.

# Product dashboard

Every product has or wants to have a product dashboard. This is the landing page for users that directs them on their happy path, links them to core features, and demonstrates value.

You can ask your engineers to build your static dashboard page OR you can create an interactive, dynamic, tailored by use case dashboard with Bento.

How?

1. Identify where in your product your dashboard will live (typically an empty dashboard page)
2. Start in Figma, design out what you want your dashboard to look like
3. Ask your engineers to add empty DIVs to your page so you can add Bento guides to the right spot
4. In parallel, start building out your different guides in Bento (empty cards, video galleries, etc.)
5. You can launch different guides for different users in the same DIV! Or if users completed something essential, automatically replace the content in the DIV.

**Some watch-outs:**

- Ask your engineers to add 1 DIV per guide, this way you can place each guide in their little home and have clarity on what will appear where, and for who
- Remember that onboarding guides launch one after the other, instead of at the same time. All other guides launch together

Here is what Bento's dashboard looks like (all built by Bento!)

[![](https://downloads.intercomcdn.com/i/o/767844055/93d0d7fe8c27c093c709c275/Screen+Shot+2023-06-20+at+1.32.06+PM.png)](https://downloads.intercomcdn.com/i/o/767844055/93d0d7fe8c27c093c709c275/Screen+Shot+2023-06-20+at+1.32.06+PM.png)

# Announcement modals

Everyone has seen modals pop up announcing an exciting new feature, and now, you can build those in Bento, to pair with or extend an onboarding experience.

[![](https://downloads.intercomcdn.com/i/o/456173366/3415e471c228b12fc4cd833b/product+announcement+modal.png?expires=1712094225&signature=d6e982e417a255125de7299053f4224719251b5f4bebe4ab05797d1eda88893b)](https://downloads.intercomcdn.com/i/o/456173366/3415e471c228b12fc4cd833b/product+announcement+modal.png?expires=1712094225&signature=d6e982e417a255125de7299053f4224719251b5f4bebe4ab05797d1eda88893b)

## What's different about announcements in Bento

1. **Users can save it for later**
   ; if it pops up at an inopportune moment, users can save it, and come back to it when ready
2. **You can target it to be launched via a hotspot/visual tag;**
   embed the announcement onto a page and
   **let users opt-in**
   (vs distracting them)
3. You can customize the modal size, position, border radius, overlay colour, presence, and shadow; styles at the per announcement level can be made in the "Preview & Style" tab in the announcement editor, account-wide style decisions can be found in "
   [Branding settings](https://everboarding.trybento.co/styles)
   "

## 🛠️ How to create and launch an announcement modal

[![](https://downloads.intercomcdn.com/i/o/841458630/ebfe6e7a04d5e64431d64445/Screen+Shot+2023-09-28+at+4.45.13+PM.png?expires=1712094225&signature=e57aee3936c335379ea4e7e4a1b3dc590398c8ffd6ebb3d2efc64b1b73cb9704)](https://downloads.intercomcdn.com/i/o/841458630/ebfe6e7a04d5e64431d64445/Screen+Shot+2023-09-28+at+4.45.13+PM.png?expires=1712094225&signature=e57aee3936c335379ea4e7e4a1b3dc590398c8ffd6ebb3d2efc64b1b73cb9704)

1. Announcements are created in the
   **[Library](https://everboarding.trybento.co/library)**
   , like any guide.
2. As you type, add in images, or embed videos, the
   **preview will automatically update**
3. Optionally add a call-to-action button that can take the user to a particular part of your app
4. Finally, decide when and how this announcement should appear

## Targeting rules for announcements

Users can see announcements in 3 ways:

- On any page when they next log in
- On a specific page

## Modal styling

You can control style per announcement or across all announcements for your org.

Here are all the styles you can change per announcement:

[![](https://downloads.intercomcdn.com/i/o/841459911/7cd0c918887b7d3c752a6f9a/Screen+Shot+2023-09-28+at+4.47.30+PM.png?expires=1712094225&signature=031a03ecb2bae25cfc9be514672f1440204458b892769d7997b748e397f8dac9)](https://downloads.intercomcdn.com/i/o/841459911/7cd0c918887b7d3c752a6f9a/Screen+Shot+2023-09-28+at+4.47.30+PM.png?expires=1712094225&signature=031a03ecb2bae25cfc9be514672f1440204458b892769d7997b748e397f8dac9)

## Save for later

Something unique to modals in Bento is that your users can save them for later and re-access them when needed.

How does this work?

- Save for later is simply a call to action button that is added to modals by default (it can be removed)
- When pressed, the announcement will be stored in the '
  [resource center](https://help.trybento.co/en/articles/7179726-bento-resource-center)
  ' in the sidebar component

Note: for folks who hide the sidebar or who have removed the back arrow, preventing access to the resource center, your users won't be able to re-access announcements.

## Surveys with modals

Our announcement modals are often used for surveys.

- Create a new announcement
- Switch the step type from information to input
- Upon doing so a pop-up will ask you to choose what input type you want to use.
- Once you set that up, type your content into the modal content field
- You will then be able to preview your modal in Bento and can launch it to your target audience

[![](https://downloads.intercomcdn.com/i/o/1009819223/f8c543b8070807c505a32e8a/Screenshot+2024-04-02+at+5_12_11%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1009819223/f8c543b8070807c505a32e8a/Screenshot+2024-04-02+at+5_12_11%E2%80%AFPM.png)

# Announcement banners

Banners are a handy way to announce a big change, new update, or share content with your users. It is less obstructive than a modal and can similarly be dismissed once the user is ready.

[![](https://downloads.intercomcdn.com/i/o/493572465/40ddce90fa355d5354df7531/Screen+Shot+2022-04-07+at+11.04.59+AM.png)](https://downloads.intercomcdn.com/i/o/493572465/40ddce90fa355d5354df7531/Screen+Shot+2022-04-07+at+11.04.59+AM.png)

Banners are another element in the ecosystem of support that help you disperse information to your users in-app

## How to create an launch a Banner

[![](https://downloads.intercomcdn.com/i/o/841460891/c834a5a0f72c3ca15f27c48a/Screen+Shot+2023-09-28+at+4.45.13+PM.png)](https://downloads.intercomcdn.com/i/o/841460891/c834a5a0f72c3ca15f27c48a/Screen+Shot+2023-09-28+at+4.45.13+PM.png)

1. Create an announcement and choose the banner option
2. Edit the banner copy, colours, and call to action

   1. You cannot include any other assets in the banners like pictures, videos, etc.

3. As you edit the banner the preview will update as well
4. Adjust who will receive the banner in "Targeting", just like for any other guide / announcement
5. Finally decide when and how the banner should appear.
   1. Inline vs. floating
   2. On every page or a specific page

# Serial CYOA: Choose multiple adventures

For many SaaS tools, onboarding is use-case specific. Choose Your Own Adventure is a great way to create a "landing experience" where a user can opt into a path (
[read more here](https://help.trybento.co/en/articles/4450132-branching-guides-choose-your-own-adventure)
).

But what happens after a user completes a path?

By default, the user gets a success banner and their next onboarding guide may be launched.

## How to create a serial CYOA experience.

When creating these branching guide experiences, you can opt in to allow users to choose another path after completing the first path.

**Note:**
we currently don't support multiple paths in parallel and find end-users tend to get distracted. Parallel paths are no better than many tabs with different help articles open – in theory lots of info but in practice can slow down progress.

[![](https://downloads.intercomcdn.com/i/o/644781952/6d06179c20b0cb3c2a0c4c45/Screen+Shot+2023-01-02+at+11.45.59+AM.png)](https://downloads.intercomcdn.com/i/o/644781952/6d06179c20b0cb3c2a0c4c45/Screen+Shot+2023-01-02+at+11.45.59+AM.png)

By default, users can hide (aka dismiss) this block if the other paths aren't relevant. To keep these cards on-screen (particularly if you plan on adding paths over time that active users should see), you can prevent hiding.

## How this looks to end users

[![](https://downloads.intercomcdn.com/i/o/644839505/a12e62f9b37f39caed77b720/Screen+Shot+2023-01-02+at+2.37.03+PM.png)](https://downloads.intercomcdn.com/i/o/644839505/a12e62f9b37f39caed77b720/Screen+Shot+2023-01-02+at+2.37.03+PM.png)

Your customers will see a timestamp for any paths that are completed. They can re-access those guides in the "Previous guides" section. From here, they can select another option.

The Hide / Dismiss link will go away if you uncheck the option to "Allow user to hide/dismiss future paths"

**Important launching call-out**

Create your CYOA guides and attach your branches to that guide. Launch your CYOA guide but DO NOT LAUNCH the branched guides.

# Branching step groups

Branching step groups are a way for users to tailor their onboarding experience to be super relevant. Sometimes a user's setup path changes depending on:

- The integrations they need
- The feature sets they're using

If you want users to make a high level decision that changes which guide they get, then check out
[Branching Guides (Choose your own Adventure)](https://help.trybento.co/en/articles/4450132-branching-guides-choose-your-own-adventure)
.

## 🧱 Branching step groups

[![](https://downloads.intercomcdn.com/i/o/443913507/68e34520cedafb74da148d57/Screen+Shot+2022-01-05+at+4.22.38+PM.png)](https://downloads.intercomcdn.com/i/o/443913507/68e34520cedafb74da148d57/Screen+Shot+2022-01-05+at+4.22.38+PM.png)

Based on a user’s selection, one or more step groups are added to their guide.

### How to:

[![](https://downloads.intercomcdn.com/i/o/842047915/cd6007fe284f8615a851430e/Screen+Shot+2023-09-29+at+11.11.00+AM.png)](https://downloads.intercomcdn.com/i/o/842047915/cd6007fe284f8615a851430e/Screen+Shot+2023-09-29+at+11.11.00+AM.png)

1. Within a step group, create a step that’s a branching step
2. Add a branching question. You can leave the Step Content blank, or, add in more context on why you want them to make this selection.
3. Define the options and map each to the appropriate step group.
4. You can always create a placeholder step group if you haven’t yet built out all of them.
5. Finally, you can decide whether a user should pick one option, or can pick multiple.

[![](https://downloads.intercomcdn.com/i/o/638170192/61b6adacb2c1743c9047db3f/Screen+Shot+2022-12-19+at+3.18.57+PM.png)](https://downloads.intercomcdn.com/i/o/638170192/61b6adacb2c1743c9047db3f/Screen+Shot+2022-12-19+at+3.18.57+PM.png)

Branching card labels (like Visual tags in the image above)
**must be unique**
or will result in unexpected image and user behaviour.

### FAQs

- When a user makes a choice, those steps will be added to their onboarding. This can make your onboarding guide very long! The longer the guide, the less likely users will complete it.
- Users are able to reset their choices in Bento so no need to worry if they make a mistake.
- Information about the selection that a user makes will show up in your
  [notifications](https://help.trybento.co/en/articles/5839161-setting-up-notifications)
  and in
  [Webhooks](https://help.trybento.co/en/articles/6122854-webhooks-integration)
  .

# CYOA (choose your own adventure): Branching guides

One of the most unique things in Bento is the ability to create branching experiences in a guide so that users can opt into a journey best suited to their environment or use-case.

You can create two kinds of branching experiences.

- This article will talk about Choose Your Own Adventure branching
  **guides.**
- This article talks about
  [branching
  **step groups.**](https://help.trybento.co/en/articles/6837600-branching-step-groups)

## Overview

Branching guides are great ways to allow users to opt into a path, whether by persona or use-case. You can create branching guides if the paths that a user might take are very different.

If paths deviate only a little (i.e. based on integration choice), you might want to create a
[branching step group](https://help.trybento.co/en/articles/6837600-branching-step-groups)
.

## 📚 Branching guides (“Choose Your Own Adventure”)

Based on a user’s selection, a new guide is launched for them.

[![](https://downloads.intercomcdn.com/i/o/638165067/da602d40ef2c43b893b4e799/Screen+Shot+2022-12-19+at+3.04.37+PM.png)](https://downloads.intercomcdn.com/i/o/638165067/da602d40ef2c43b893b4e799/Screen+Shot+2022-12-19+at+3.04.37+PM.png)

How to:

[![](https://downloads.intercomcdn.com/i/o/842077796/8aebd57d96c3f4673a139993/Screen+Shot+2023-09-29+at+11.44.10+AM.png)](https://downloads.intercomcdn.com/i/o/842077796/8aebd57d96c3f4673a139993/Screen+Shot+2023-09-29+at+11.44.10+AM.png)

1. From the Create New modal, pick Onboarding and then CYOA. This will generate a CYOA template.

**Note**
: do not add additional steps to this! A CYOA guide is a single branching step guide. 2. Create options. You can create placeholder guides from here, or link to guides you've already built out. 3. Choose whether to show the step as a
**dropdown or as cards**
(Hint: if you’re using any of the in-line components, we think cards look much nicer). 4. Finally, decide whether you want users to be able to
**[choose additional paths](https://help.trybento.co/en/articles/6864294-serial-cyoa-choose-multiple-adventures)**
after they've completed the first.

**Note:**
while it is possible to create a "normal" branching step that branches to guides, those are
**not**
considered CYOA and will not have the ability for users to pick additional paths. CYOA guides come with a unique visual design that can carry forward into the "All Guides" view for things like
[serial experiences](https://help.trybento.co/en/articles/6864294-serial-cyoa-choose-multiple-adventures)
.

Branching card labels (like Create a guide in the image below)
**must be unique**
or will result in unexpected image and user behaviour.

[![](https://downloads.intercomcdn.com/i/o/638166012/69c9c1851e61ef6f7b87ef16/Screen+Shot+2022-12-19+at+3.06.54+PM.png)](https://downloads.intercomcdn.com/i/o/638166012/69c9c1851e61ef6f7b87ef16/Screen+Shot+2022-12-19+at+3.06.54+PM.png)

### Branching cards

- We support all image formats 9png, jpeg, svg). We recommend svg formats for sharpness. We don't recommend jpeg since the backgrounds aren't transparent.
- Size recommendations vary depending on where you want the image to be in the card. Ultimately, size is up to you so feel free to experiment.
- For anything other than background images we recommend: 32-48px. Note: We have a size cap at 60px. If you upload a large image it will be resized however the sharpness will be captured.
- For background images the image will fill up the entire card size. Card size: 290x106. Images will resize to try and fit as much of the image in the card, for sharpness use a larger image. Keep in mind if you use background images you will need to factor in your text color.

[![](https://downloads.intercomcdn.com/i/o/835962806/ac0e0ea2c7b91c9644f84e88/Screen+Shot+2023-09-21+at+11.13.42+AM.png)](https://downloads.intercomcdn.com/i/o/835962806/ac0e0ea2c7b91c9644f84e88/Screen+Shot+2023-09-21+at+11.13.42+AM.png)

**Important launching call-out**

Create your CYOA guides and attach your branches to that guide. Launch your CYOA guide but DO NOT LAUNCH the branched guides.

#### **Additional Watch outs:**

1. Users can only choose 1 guide at this time.
2. We do not recommend putting any steps or step groups after the branching question. Because Bento only shows 1 guide at a time, it’ll create a jarring user experience to make a selection but not be immediately taken to the results of that step and instead be asked to take other actions.
3. Step names will not be shown to the end user for this guide type since you are already showing the guide name, the guide content and the branching question.

# Fire an event to your app via Bento-element click

One of the easiest ways to integrate actions in Bento with actions in your own app is via an event. Bento's CTAs (bottom of the step, special analytics) and inline buttons both support this.

## Popular use cases

- Open a modal in your app (that doesn't have a unique URL)
- Animate an element on the page.

We recommend using CTAs because their clicks are tracked in analytics.

[![](https://downloads.intercomcdn.com/i/o/843815207/71b8cab47f5f514341918397/Screen+Shot+2023-10-02+at+12.22.10+PM.png)](https://downloads.intercomcdn.com/i/o/843815207/71b8cab47f5f514341918397/Screen+Shot+2023-10-02+at+12.22.10+PM.png)

## [Eng required] Receiving these events

To respond to these events, you'll need to add a document listener in your application javascript.

```
document.addEventListener('bento-buttonClicked', function(e) { if (e.detail.message === 'my-event-name') { // take action here } });
```

If you're using react hooks, you'd want to use the normal react useCallback/useEffect paradigm:

```
const bentoClickHandler = React.useCallback((e) => { if (e.detail.message === 'my-event-name') { // take action here } }, [ /* any dependencies used in the function */ ]); useEffect(() => { document.addEventListener('bento-buttonClicked', bentoClickHandler); return () => { document.removeEventListener('bento-buttonClicked', bentoClickHandler); } }, [bentoClickHandler]);
```

# Search your help center

When users have completed their guides and the Bento sidebar is still active you can offer your users a way to search your help center.

Bento supports searching Zendesk and Intercom help centers (currently).

To enable this follow these steps:

1. Head to the
   [Resource Center](https://everboarding.trybento.co/resource-center)
   in Bento
2. Turn on the search field
3. Choose your help center platform (Zendesk or Intercom)
4. Paste in the URL for your help center
5. This will allow users to search for articles which will open in a new tab.

Customers with the Zendesk integration as part of their plan can do a deeper integration that includes rendering articles
_in_
the Bento sidebar as part of search results, and even filing tickets or controlling the chat window.

[![](https://downloads.intercomcdn.com/i/o/831067126/08c283d21eaf6ebd8e2356bc/Screen+Shot+2023-09-14+at+5.55.05+PM.png)](https://downloads.intercomcdn.com/i/o/831067126/08c283d21eaf6ebd8e2356bc/Screen+Shot+2023-09-14+at+5.55.05+PM.png)

## Advanced integration UX

For customers with the Zendesk integration, you can render search results in the Bento sidebar.

[![](https://downloads.intercomcdn.com/i/o/831068395/87bf1339df2d7771c6b7c131/ZD+UX.png)](https://downloads.intercomcdn.com/i/o/831068395/87bf1339df2d7771c6b7c131/ZD+UX.png)

# Bento resource center

The Resource Center view appears when guides are completed. It houses active, completed, and saved experiences that you launched to various users. It also houses our help center integrations and quick links to important pages.

When does the resource center show up, inline:

- If a user has no Bento guides, they will not see the resource center inline. If you don't want your users to see a blank page, you can hide the page, see more
  [here](https://docs.trybento.co/docs/guides/redirecting-or-hiding-bento)
  .
- If a user only has one guide they will not see the resource center until they complete the guide. (You will notice there is no back arrow to access the resource center in this case)
- If a user has multiple active and/or completed guides they will see the resource center inline.

All resource center settings can be controlled from the
[Resource center page in Bento](https://everboarding.trybento.co/resource-center)
.

First, decide where the resource center shows up (once guides are complete)

[![](https://downloads.intercomcdn.com/i/o/812912040/d887ebeca7c6dff5fe9335cd/Screen+Shot+2023-08-22+at+9.17.25+AM.png)](https://downloads.intercomcdn.com/i/o/812912040/d887ebeca7c6dff5fe9335cd/Screen+Shot+2023-08-22+at+9.17.25+AM.png)

Next, control the sections of the resource center. The resource center view will showcase the guides you have completed, in progress, and upcoming. You can control the title text as well as the various section headers from the
[Resource center page in Bento](https://everboarding.trybento.co/resource-center)

You can also add
**links**
to the resource center. This will appear as small cards with a custom logo / image below the guide sections.

[![](https://downloads.intercomcdn.com/i/o/696888059/5efeb23813fbc5fce02f8914/allguides.jpg)](https://downloads.intercomcdn.com/i/o/696888059/5efeb23813fbc5fce02f8914/allguides.jpg)

You can also set up your help center intergration. We currently allow you to
[search your Intercom help center](https://help.trybento.co/en/articles/7180005-search-your-help-center)
and have a robust
[Zendesk integration](https://help.trybento.co/en/articles/8059349-zendesk-integration)
.

Here is what the Bento resource center looks like in the Sidebar:

[![](https://downloads.intercomcdn.com/i/o/696967507/ddbd335833f36afd6e482ca9/Screen+Shot+2023-03-22+at+3.58.35+PM.png)](https://downloads.intercomcdn.com/i/o/696967507/ddbd335833f36afd6e482ca9/Screen+Shot+2023-03-22+at+3.58.35+PM.png)

# Auto-completing steps

Nothing feels quite as good to an end-user as taking a key action in-app, and seeing their progress bar automatically move forward. To solve for this, simply set any
**action-steps**
to auto-complete.

## Auto completing via data

[![](https://downloads.intercomcdn.com/i/o/756962789/830761368f11a8529fd9b5ea/Screen+Recording+2023-06-05+at+02.51.59+PM.gif)](https://downloads.intercomcdn.com/i/o/756962789/830761368f11a8529fd9b5ea/Screen+Recording+2023-06-05+at+02.51.59+PM.gif)

Any events or attributes that you share with Bento can be used to automatically complete a step. To pass these in, either:

- Set up your
  [Segment integration](https://help.trybento.co/en/articles/6122672-segment-integration)
  , or
- Directly send in attributes and
  [events](https://www.notion.so/trybento/Bento-installation-d860652453b34de89420a475df379a8e#c9b6b9b6d52e4e1c9aa6102a7dc7ab2e)

If you want to complete a step via an event, you can also define any properties in the payload.

## Auto complete via other Bento guide

If you want the step of one guide to complete based on the completion of another guide, you can set that up via Bento!

- Navigate to the step you want to auto-complete, make sure it is an 'action' step
- Choose 'Automatic (data), choose 'Another guide's completion' and choose which guide.

[![](https://downloads.intercomcdn.com/i/o/843813777/6f6946bde8c571170f0164c8/Screen+Shot+2023-10-02+at+12.19.25+PM.png)](https://downloads.intercomcdn.com/i/o/843813777/6f6946bde8c571170f0164c8/Screen+Shot+2023-10-02+at+12.19.25+PM.png)

## Auto complete via button click

[![](https://downloads.intercomcdn.com/i/o/843813952/edf28d80c807944253ef3b8f/Screen+Shot+2023-10-02+at+12.20.28+PM.png)](https://downloads.intercomcdn.com/i/o/843813952/edf28d80c807944253ef3b8f/Screen+Shot+2023-10-02+at+12.20.28+PM.png)

While backend data and events are a lot more reliable for denoting an action was taken, you can also track button clicks as a way to mark a step as completed.

Once you set to Automatic (button click), you'll be taken through the visual tag experience to identify the element that should be tracked, for example a "submit" button or an "invite" button.

By default, steps that are set to auto complete can be manually completed by users as well by ticking the checkbox in the nested guide or pressing the number in the flat and compact guide.

If you don't want users to be able to manually complete steps that are set to auto-complete you can control this from the guide editor.

1. Create a new guide or edit steps in an existing guide
2. Choose auto complete either by data or button-click
3. In the modal that pops up, check or uncheck the box for "Allow users to manually complete/incomplete"

**_Note:_**
_If your step has a manual CTA that allows the step to be marked as complete it will be manually completed._

You can test this functionality when you preview your guides!

## QA'ing step completion

Once you've set up step completion you may want to check that it works. Trigger the event and then head to the
[Data tab](https://everboarding.trybento.co/data-and-integrations)
where you'll be able to see the list of events that have been passed into Bento.

[![](https://downloads.intercomcdn.com/i/o/634816112/ea4b6d1f10b199c53d0bf43a/Screen+Shot+2022-12-13+at+9.31.22+PM.png)](https://downloads.intercomcdn.com/i/o/634816112/ea4b6d1f10b199c53d0bf43a/Screen+Shot+2022-12-13+at+9.31.22+PM.png)

Click on any of them to see metadata about the most recent event, who triggered it, and what step was completed by it,

Note: For Flow guides autocomplete will only work the FIRST time someone interacts with the flow.

# Upload files

Use our file upload button to collect files from your end users as part of their onboarding journey.

This feature requires a few set-up steps:

- In Google Drive, create a folder where you want Bento to upload files. Grant “READ” and “EDIT” permissions to
  **[uploads@trybento.co](mailto:uploads@trybento.co)**
  .
- Once that’s created, click into the Drive and
  **copy the folder ID**
  from the URL and send that to us (
  [support@trybento.co](mailto:support@trybento.co)
  )

[![](https://downloads.intercomcdn.com/i/o/606125528/a27b3f031d8af6b10df840be/id.png)](https://downloads.intercomcdn.com/i/o/606125528/a27b3f031d8af6b10df840be/id.png)

We'll let you know when the configuration is done on our end. Once it's done, you should refresh and see “File Upload” as a component in the editor.

[![](https://downloads.intercomcdn.com/i/o/606127358/e8cd6696fabc0e1e9218c5fb/Screen+Shot+2022-10-27+at+6.28.24+PM.png)](https://downloads.intercomcdn.com/i/o/606127358/e8cd6696fabc0e1e9218c5fb/Screen+Shot+2022-10-27+at+6.28.24+PM.png)

To use the feature:

- Add the file upload component to a step in your guide
- In your step description, include any relevant context for your users
- Modify the button copy
- Set a consistent name for all uploads (Bento will, by default, append the accountName to the fileName)

Note: Your users can upload multiple files using the one button

# Dynamic step groups: Add step groups to guides based on attributes

Often you want every account to get the "Welcome" part of your onboarding guide however, the next steps may need to be different based on customer use case, purchased plan, etc.

With dynamic step groups, you can add step groups to an onboarding guide based on account attributes. Similar to how you would target guides to various accounts.

## How to add a dynamic step group to a guide

1. Create your base onboarding guide from the guide library
2. Navigate to the 'Step groups' tab and create the step group you want to dynamically add
3. From the step group editor, navigate to the 'Targeting' tab and choose which attributes you want to use to launch the step group. Don't forget to accurately choose 'any' vs. 'all' based on your attribute list.
4. Choose which guide you want the step group to be added to and hit 'Save to step group'
5. You can then launch your base onboarding guide to relevant users and see how they different based on your dynamic step group targeting
6. See important watch-outs below!

[![](https://downloads.intercomcdn.com/i/o/584213915/d966de62154d11e8a0900a82/Screen+Shot+2022-09-21+at+10.18.48+AM.png)](https://downloads.intercomcdn.com/i/o/584213915/d966de62154d11e8a0900a82/Screen+Shot+2022-09-21+at+10.18.48+AM.png)

## Watch-outs

- You can only use account attributes, not user attributes
- Analytics for the dynamically added step group are not captured
- Changes to the step group will not propagate to live guides (guides that have already been viewed by customers)
- Step groups will not be deleted if the account no longer matches the targeting attributes

Note: This is a standard plan feature, let us know if you are interested.

# Modifying guides for an account

A really unique part of building activation journeys with Bento is that you can change the content of a customer's guide even after it's been launched, or is in flight. For example, a check-in call might yield a new path forward, or shed light on which features are most relevant for this particular customer.

## How to modify a guide that's launched

To change what a customer is seeing, simply select the customer from the
[Customer's page](https://everboarding.trybento.co/customers)
and pick the relevant guide. From there, add, remove or change the order of step groups. You can even change the step content – for example, include next steps or swap out a generic video for a custom one filmed in their instance!

## Watch-outs

Once you modify a guide for a specific customer, it is considered "special" so changes to the underlying guide template will not be sync'd. We don't want to take risks in overriding custom content!

Second, once guides are "completed" you can still add step groups, but
**that won't reset the guide to "incomplete":**

- Users won't get a new success-message when they complete the guide.
- If the user is onto their next guide, they won't automatically see new content in a completed guide unless they deliberately return to their Active Guides view (pretty rare).
- All to say, we really don't recommend futzing with guides that have been "completed" and recommend instead launching a new guide for that customer.
