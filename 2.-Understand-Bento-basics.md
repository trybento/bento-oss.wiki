# What are the different step types?

Onboarding experiences tend to be a mix of actions that users need to take, and setting context so users know what to expect and why.

Bento provides
**4 types of steps**
that each come with different default behavior to make your guide experience more engaging and effective.

![basics_What are the different step types__1](https://github.com/trybento/bento-oss/assets/7033564/d0a2898e-79cb-46d5-b57a-ba38e0ade7c7)

## Step types

1. **Informative:**
   usually FYI, videos or intro'ing concepts. There's no action for the user to take.
2. **Action:**
   a specific task that a user should take. You can set it to optional or required.
3. **[Branching:](https://help.trybento.co/en/articles/4450132-branching-let-your-users-define-their-own-path)**
   a step where a user makes a choice among options you set, and they will either get new step groups added to their guide, or get a new guide.
4. **[Input](https://help.trybento.co/en/articles/6421726-input-fields)**
   : a step where you can ask a user a question and they can provide you a response

## Behaviors

**Informative steps:**

- Call to Action: "Next"
- Success: transitions automatically to the next step

**Optional action:**

- Call to Action: "Done" and "Skip"
- Success: Lightweight success message before transitioning to the next step

**Required actions:**

- Call to Action: "Mark as complete" and "Skip"
- If a user skips a required step, they will see a transition screen that tells them to come back to this later.
- Users will not be able to complete their guide and get a new one until all required steps are completed.

## Best practices

We recommend mixing it up!

Too many required steps can make a guide feel heavy and discouraging, while purely informative guides aren't effective at helping users take the actions that actually help them learn.

# What are step groups (aka Modules)?

Step groups are the groups of steps that make up Standard guides. Step groups allow you to organize steps in a logical way and re-use them for different guides as needed.

## 🚶‍♀️ Lets walk through an example

For instance, imagine you have admin users and end-users. You want both the admin users and end-users to "Get started" however everything else in their onboarding is different.

<img width="583" alt="basics_What are step groups (aka Modules)__2" src="https://github.com/trybento/bento-oss/assets/7033564/053e6ae1-ad64-423b-8ad0-f7ed9488efe1">

You can use the same step group "Get started with Bento" in both of their guides, even if every other step group / step is different.

## How to create a step group

1. Decide what type of Guide you want to create from the Guide
   **[Library](https://everboarding.trybento.co/library)
   . Step groups only pertain to onboarding or contextual checklists.**
2. Once you are in the guide editor, Add a new step group or choose one you have already created
<img width="525" alt="basics_What are step groups (aka Modules)__3" src="https://github.com/trybento/bento-oss/assets/7033564/03702712-eb48-446f-bdb2-1b1cd15dbba5">

3. You can add steps, include images, videos, links, call-outs and more in each
    1. We recommend including 2-3 steps per group
    2. Optionally add a call-to-action button that can take the user to a particular part of your app

4. Finally, save the step group and continue creating your guide

## When to use a step group

Use a step group when you want to create a set of steps that are repeatable and can be incorporated into other guides, they serve as a nested set of steps that the user can clearly walk through.

We would love your feedback on step groups. Some users love the repeatability, others don't this it is useful. React to let us know where do you fall!

**Step groups that are edited in one guide will propagate to all guides they are used in. Duplicate the step group if you don't want changed to propagate.**

# Styles: Checklist layouts and hiding steps

Checklists can be created in 4 different styles (stay tuned for more styles) to best align to the aesthetic of your product and vision:

- Nested
- Flat
- Compact
- Timeline

Choose a checklist-style when you create a "New user checklist" or set your org's default style in branding [settings](https://everboarding.trybento.co/styles).

**From the preview tab of any checklist guide you can also switch between styles and launch the updated style.**

## Nested

Nested guides allow you to provide detailed information to your users in each step. You can include multiple forms of media (e.g., pictures, videos, gifs, etc.), many lines of text, and links / calls to action.

The Nested guides are often made up of many steps and are most relevant for more complex products and onboarding flows.

[![](https://downloads.intercomcdn.com/i/o/491443606/b98cdd3ed99a86f6b607f6e2/Screen+Shot+2022-04-04+at+11.13.34+AM.png)](https://downloads.intercomcdn.com/i/o/491443606/b98cdd3ed99a86f6b607f6e2/Screen+Shot+2022-04-04+at+11.13.34+AM.png)

## Flat

Flat guides are meant for simple onboarding flows to clearly outline the few required steps, include call to actions, and link users to relevant documentation as needed.

The step descriptions will be 'inline' with the titles rather than requiring the user to open the steps to expose the description, this is true for guides inline and in the sidebar.

You can include all content types and branching in flat guides but it may require you to adjust the step height.

[![](https://downloads.intercomcdn.com/i/o/491444856/7b15cd5f8403a93678fbe1b9/Screen+Shot+2022-04-04+at+11.10.04+AM.png)](https://downloads.intercomcdn.com/i/o/491444856/7b15cd5f8403a93678fbe1b9/Screen+Shot+2022-04-04+at+11.10.04+AM.png)

Note: We recommend step descriptions for flat guide to be quite short to avoid a jarring UX.

## Compact

The compact layout most closely resembles the nested layout in terms of the assets you can include and the length of the steps.

The compact layout allows you to show the simple steps required for onboarding upfront, followed by more detail guidance when the user clicks into the experience.

[![](https://downloads.intercomcdn.com/i/o/552866408/8ca41fd8f2f08020007b9bd0/Screen+Recording+2022-07-26+at+04.04.42+PM.gif)](https://downloads.intercomcdn.com/i/o/552866408/8ca41fd8f2f08020007b9bd0/Screen+Recording+2022-07-26+at+04.04.42+PM.gif)

## Timeline

The timeline layout gives you the opportunity for horizontal scroll / navigation rather than vertical like the other layouts.

It is great for simple onboarding steps that are more informational rather than action-oriented.

[![](https://downloads.intercomcdn.com/i/o/627968325/9e8f99290cf9811e4ece730d/Screen+Recording+2022-12-02+at+11.15.16+AM.gif)](https://downloads.intercomcdn.com/i/o/627968325/9e8f99290cf9811e4ece730d/Screen+Recording+2022-12-02+at+11.15.16+AM.gif)

**_If there are any other guide themes or styles you would like to see send us your inspiration and we will help you create them!_**

## Hiding completed steps in checklists

For flat and compact guides you can hide completed steps from the inline and sidebar checklist.

1. In the styles tab of any checklist make sure the layout is flat or compact
2. Select "Hide completed steps"
3. Play with the preview to see what the end user experience looks like

[![](https://downloads.intercomcdn.com/i/o/813287870/c3ce297bb15981891c9798dd/Screen+Shot+2023-08-22+at+4.31.49+PM.png)](https://downloads.intercomcdn.com/i/o/813287870/c3ce297bb15981891c9798dd/Screen+Shot+2023-08-22+at+4.31.49+PM.png)

# How do I preview my guide?

To get a sense of what your guide will look like once launched we offer various preview options (depending on the type of guide).

## Preview new user checklists and contextual guides

To access the preview when creating these guides you need to navigate to the "Preview" tab. This will show you a preview of your guide's inline and as a side bar. You can interact with your guides just as you would in-app. This includes:

- completing and un-completing steps
- clicking CTAs
- exploring the branching journey

  - Note: you can only preview one level of branching, not any nested levels

**WARNING:**
If your guides include relative links you will not be able to accurately click through them in preview mode. To test links please include the full URL.

## Preview announcements

Announcement previews live update as you are creating the announcement on the same page as the editor so you can see exactly what the announcement will look like in real time!

[![](https://downloads.intercomcdn.com/i/o/841427499/cbc9cf84d8da1626d6c1ad5c/Screen+Shot+2023-09-28+at+3.56.59+PM.png)](https://downloads.intercomcdn.com/i/o/841427499/cbc9cf84d8da1626d6c1ad5c/Screen+Shot+2023-09-28+at+3.56.59+PM.png)

Note: if you want to see the interaction across multiple guides you will need to do this in your app via a test account

## Preview flows, tooltips, or embedded guides

For content that is anchored to an element in your page like tooltips, and embedded inline contextual guides you can see what they will look like in your app.

Go through the WYSIWYG builder experience to determine where your guide should appear. Once completed you will see the URL and selected element in the targeting tab.

[![](https://downloads.intercomcdn.com/i/o/616577875/fe168ea22191d2d38c7d82f1/Screen+Shot+2022-11-14+at+2.31.29+PM.png)](https://downloads.intercomcdn.com/i/o/616577875/fe168ea22191d2d38c7d82f1/Screen+Shot+2022-11-14+at+2.31.29+PM.png)

From the Content or Preview & Style tab you can hit the "Preview in your app" button to remind yourself where your guide will appear in-app and how it will look.

If you are using 'autocomplete on button click' you can also test this from the Preview experience. You cannot test autocomplete via events or attributes from the preview experience.

[![](https://downloads.intercomcdn.com/i/o/989633040/afb0c1dab578b3a1a284050d/Screenshot+2024-03-12+at+4_00_26%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/989633040/afb0c1dab578b3a1a284050d/Screenshot+2024-03-12+at+4_00_26%E2%80%AFPM.png)

# What do the guide states mean?

## **Draft**

Not launched to anyone

## **Live**

Launched to customers who meet the targeting rules not and into the future (as long as the guide is live)

## **Stopped**

No longer launching to
_new users and customers_
but the guide is still available for users who already have it.

## **Removed**

Archived for all end users. Guide template still remains in Bento so you can see its analytics and even duplicate it for future usage.

## **Deleted**

You'll never actually see this state because a deleted guide is fully wiped from the database!

# Where will my onboarding checklist appear?

The short answer:

1. In the Bento sidebar, and
2. In any single location in your app, where you'd like to embed the checklist. Standalone pages and the "dashboard" of your app are the two most popular locations.

We see a
[4x increase](https://www.trybento.co/articles/inline-guides-outperform-tooltips)
in engagement when checklists are presented inline compared to just in the sidebar.

_Here's an example of Bento's own onboarding guide, embedded in our home page_

[![](https://downloads.intercomcdn.com/i/o/606787350/e467042d0ef263455d19db3f/Onboarding+with+input.png)](https://downloads.intercomcdn.com/i/o/606787350/e467042d0ef263455d19db3f/Onboarding+with+input.png)

**Prerequisites**

- Before you can launch to customers, an engineer on your team needs to
  [install the Bento snippet](https://docs.trybento.co/docs/getting-started/installation)
- You can choose the location of your guide without engineering involvement. All you need is to use the
  [Chrome extension](https://chromewebstore.google.com/detail/bento-everboarding/mnkfhhnggknjbejmghgocgaopaockhfo)

## Embed your inline guide

[![](https://downloads.intercomcdn.com/i/o/930877434/6384307800202828a3b00067/Screenshot+2024-01-11+at+10.28.06%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/930877434/6384307800202828a3b00067/Screenshot+2024-01-11+at+10.28.06%E2%80%AFAM.png)

1. Create the onboarding guide that you want to embed inline in your app
2. Navigate to the Location & style tab of that guide and set the location The guide can appear just in the sidebar or both in the sidebar and inline.
3. When you set the location don't forget to save!
4. The location for all your onboarding checklists will be the same. For onboarding checklists we follow the principle of progressive disclosure.
   **Your users will get one onboarding guide at a time. The subsequent guides will be 'unlocked' by the completion of the previous.**

If you want your guide
**only**
in the inline and not in the sidebar, you can adjust your
[toggle visibility](https://help.trybento.co/en/articles/6866197-styles-sidebar#h_9c18f57ead)
in Settings.

**Watch-outs**

- You cannot embed a Bento guide _in_ an iframe on your page.
- Bento's components are designed to be responsive for web. By default, they're hidden in viewports < 600px in width and height, but you can override that in Settings.

# Bento analytics

Bento provides data about the performance of your guides at different levels of fidelity, from an overall perspective, to a specific guide and customer.

_Note: All data is populated in Bento on the hour. You may notice a lag and this is the reason._

## Overall

In the top level Analytics page you can see a summary of guides launched over the past 30 days.

[![](https://downloads.intercomcdn.com/i/o/744731579/6539946192025a173ec5b52b/Screen+Shot+2023-05-18+at+10.38.24+AM.png)](https://downloads.intercomcdn.com/i/o/744731579/6539946192025a173ec5b52b/Screen+Shot+2023-05-18+at+10.38.24+AM.png)

To drill in, you'll see summary tables grouped by guide type. This data is for the lifetime of the guide. You'll also see the ability to export this data by CSV, or click into any guide's name to see detailed Guide Analytics.

Multistep checklist guides show:

- User viewed: Number of users who have seen the guide
- Number engaged: Number of users who have completed at least 1 step in the guide
- Avg steps completed: Of users who engaged, on how many steps did they complete

Single step guides (Announcements, tooltips, and embedded components) show:

- Users viewed
- Number engaged
- % dismissed: Number of users who dismissed / number of users viewed

## Guide Analytics

Guide analytics show you specific data about a guide. For example, the number of accounts or users who have viewed and the number who have engaged.

[![](https://downloads.intercomcdn.com/i/o/744988497/e4cf22001fc08e501e0e4218/Analytics.gif)](https://downloads.intercomcdn.com/i/o/744988497/e4cf22001fc08e501e0e4218/Analytics.gif)

### **Overview stats**

The specific cards shown vary, based on your guide type.

[![](https://downloads.intercomcdn.com/i/o/745019720/a17c933aad09868897cfaeb7/Overview.png)](https://downloads.intercomcdn.com/i/o/745019720/a17c933aad09868897cfaeb7/Overview.png)

#### **Multistep guides**

- For example, if you have step(s) with input fields, we'll show a card of the number of respondents (along with a link to download responses)
- User-guides will show Users viewed and Users engaged (users who have completed 1+ steps)
- Account-guides will show Accounts viewed and Accounts engaged
- Multistep guides will also show the Avg
  **core steps**
  completed. This excludes branching steps and any customized guides, since the total number of steps will vary

#### **Announcements, tooltips, and embeds**

If announcement, tooltip or embedded card, we'll show you stats that are related to users' engagement with your calls to action.

### **Detailed step performance**

Next, we'll show you detailed performance on each step. For steps that track actual completion, we'll show you % completed (compared to users or accounts viewed).

- This doesn't include any steps that get added to the guide via branching
- You can also download a CSV of per user level data for further analysis

[![](https://downloads.intercomcdn.com/i/o/744759077/74f1bab3ba5e41d4a6f19982/Screen+Shot+2023-05-18+at+11.06.08+AM.png)](https://downloads.intercomcdn.com/i/o/744759077/74f1bab3ba5e41d4a6f19982/Screen+Shot+2023-05-18+at+11.06.08+AM.png)

### **Account performance**

[![](https://downloads.intercomcdn.com/i/o/745020700/684ae5250ba461b39e647a65/Screen+Shot+2023-05-18+at+2.22.27+PM.png)](https://downloads.intercomcdn.com/i/o/745020700/684ae5250ba461b39e647a65/Screen+Shot+2023-05-18+at+2.22.27+PM.png)

- See
  **core steps**
  completed by each account who's active in the guide
- Last guide activity refers to the last time a user in that account interacted with the guide

### **Branching selections**

For guides with branching questions, see how many accounts or users picked each path.

- Count of users / accounts selected is grouped by the step group that is added
- Step groups that were once in the guide, but now removed, are shown at the bottom in their own section
- Completion rate refers to overall completion rate of that step in all guides where it is used. One of the benefits of Bento is the ability to re-use step groups across guides, and see its overall effectiveness.

## Customer Analytics

Finally, for each customer, you can see detailed stats that help you understand the guides they've gotten, and their overall engagement. Check out th

- Click "Manage guides" to understand the guide stats
- Click into a user to understand the user level data.

[![](https://downloads.intercomcdn.com/i/o/841440060/874de740749dd7ffe1e65098/Screen+Shot+2023-09-28+at+4.14.09+PM.png)](https://downloads.intercomcdn.com/i/o/841440060/874de740749dd7ffe1e65098/Screen+Shot+2023-09-28+at+4.14.09+PM.png)

**Note**
: This data includes your customers as well as your own employees who may be logging into a customer's account and interacting with guides.

## Exporting data

Nearly every analytics view in Bento is easily
**downloadable as a CSV from the template**
. But if you want to integrate this data into your systems, we encourage leveraging integrations such as:

- [Amplitude](https://help.trybento.co/en/articles/6978743-amplitude-integration)
- [Salesforce](https://help.trybento.co/en/articles/7208761-salesforce-integration)
- [Zapier](https://help.trybento.co/en/articles/7153515-zapier-integration)
- [Webhooks](https://help.trybento.co/en/articles/6122854-webhooks-integration)

# Insights from Bento Analytics

[Bento's analytics](https://help.trybento.co/en/articles/7919468-bento-analytics)
fundamentally serve to help you make better decisions around:

- How to iterate on your guide content
- Where to invest in the core product experience to reduce friction
- Empowering CS and Sales teams to have more effective conversations

## Example questions

### What do my users want to do in my product?

**Feature to use:**

Use CYOA and branching questions to offer users paths that go beyond: "what is your role".

**Analytics to look at:**

- Distribution of users who picked each path
- The step completion rate of the paths they picked

**So what:**

- If one path is rarely picked, or has really low completion rates, consider offering a different choice, or wording the option differently

### **Am I using the right form factor for my users?**

**Feature to use:**

- Bento offers a wide range of embedded components like checklists, or you can try a traditional tour.
- Run a split test to see high level engagement rates

**Analytics to look at:**

- The "Engagement" stat tells you how many users are completing at least one step of the guide.
- It gives you a sense of what portion of your customers are even engaging and how effective the form factor is

**So what:**

- Keep investing in the form factor that gets higher engagement and from there, tweak length and content to get stronger completion rates.

### **Is the content in my guide effective?**

**Feature to use:**

- Content can include text, rich media like screenshots, GIFs and videos, as well as interactive content like branching choices or input fields
- The Bento editor has a word count that will dynamically change colors as you approach thresholds.
- These thresholds are determined
  _per guide type_
  based on step completion rates we see across our customers' guides

**Analytics to look at:**

- For multistep guides, look at drop-offs in step completion
- For announcements, embedded guides, tooltips, CTA clicks also help you understand if people are interested in what you are sharing

**So what:**

- Guides that are too long (>6 steps) are rarely completed so you will see drop-off in the later steps, or steps that are verbose.

  - Use our GPT-powered editor to make steps more concise and action oriented

- If you see users completing steps out of order (bottom of the funnel is larger than the top) this means the important information is at the bottom

  - Move those steps earlier and you can even push those changes live to users who currently have the guide

- Required input steps also often block guide completion

  - You can make steps optional instead of required

### Is this guide making my users take the right actions?

**Feature to use:**

- For any checklist guide, we recommend adding
  [auto-completion](https://help.trybento.co/en/articles/5853146-auto-completing-steps)
  to a step. This way when a step is completed you know it is because they actually did the action.
- Our
  [split testing](https://help.trybento.co/en/articles/7437765-split-testing)
  functionality allows you to create a hold-out group that doesn't get any guide experiences.

**Analytics to look at:**

- Step completion rate for auto complete steps
- Integrate Bento into your product analytics tool (i.e. Amplitude) to tie to feature usage

**So what:**

- Every growth experience should be driving user behavior over time, so if it's not, go ahead and sunset it, or try targeting a specific persona instead of "all users"

# Reset or change your Bento password

If you have forgotten your password for accessing Bento, or would like to change your existing password, you can use the password reset tool on the login page.
**Note that this does not apply to users logging in with Google SSO.**

1. Log out of Bento if you are currently logged in.
2. On the log in page, click on
   _Forgot your password or don't have one? Click here_
   .
3. You will be prompted to enter your email address. Once submitted, you'll receive a password reset link in your email inbox. Click the link and follow the steps to set a new password for your account.
4. Once complete, log into Bento using your email address and the new password you set above.

# Guide overview

## Overview on guides

Guides are the primary experience that is launched to a customer. For example, a guide to enable an admin user to configure and connect to appropriate data systems. Or a guide to enable an end-user to kickoff a request that their company has previously set up.

- You’re able to launch as many guides as you want to a user, but to help customers stay focused (and not overwhelmed), users only see one guide at a time.

### Guides, step groups and steps

Guides are made up of step groups, which contain the actual steps. Why step groups? It’s easier to remember the themes of tasks, as opposed to a full list of tasks. Plus, this way you can reorder the step groups in a guide without having to recreate the guide itself.

- Best performing guides seem to have fewer than 8 steps, spread out over 2-3 step groups.

### **Completing guides**

When one guide is completed, the user will get a success banner and then unlock the next guide. This is particularly useful when there are steps that are dependent on the completion of other steps. This way, you can create a progressive journey that unlocks as a user makes progress.

### **Guide types**

Bento supports both account and user guides

- Account guides are shared among users and are well suited for configuration steps (i.e. only one user at a company needs to set up the integration or define a setting)
- User guides are 1 per user. They’re well suited for enabling each user to come up to speed and track their own individual progress

## Tips for creating guides

### **If you already have your customer journey mapped out**

Go ahead and create a guide, and then create the step group within the guide. Step groups should be chapters, for example, “integrate with key data sources” that contains steps pointing to the critical sources (and what value integrating gets you).

- As you create and save step groups, they’ll be stored in your step group templates so you can reuse them in other guides.
- If you delete a step group from a guide, it’s not gone! It’s just gone from this guide and can always be re-added.

### If you don’t have your customer journey mapped out

Start by defining what the first aha moment is. Then, map out the shortest set of actions a user needs to take. You might not know the exact order of operations, but you can always change that later.

- If you have < 5 steps, consider making it just a single step group
- If you have > 5 steps consider making 1 or 2 step groups based on any themes the steps share.
- For example in Bento, we’ll have a step group about making guides, and a different step group about customizing the look & feel of your Bento components.

# Guide library organization

The guide library in Bento houses all experiences (except split tests and NPS suveys). It is where you will find all the in-app guide experiences that you or your team have created for your users

## Private vs. public name

The name of the guide that will show up in the guide library is by default the guide title that you set.

- For checklists and announcements, we have the option to set a private name for your guide for more clear labelling and organization.
- For tooltips, flows, embedded cards, the guide title will never show to your users so a private name is not required.

### Setting a template private name

- **If you want to set a private name, reach out and we will turn on the feature flag for you.**
- Navigate to any onboarding guide or contextual checklist template
- Click into the 3-dot menu at the top left and choose "Details"
- Here you can set guide scope and the private name of your guide.

[![](https://downloads.intercomcdn.com/i/o/930888844/d36e79922d86c519c594eb6b/Screenshot+2024-01-11+at+10.37.45%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/930888844/d36e79922d86c519c594eb6b/Screenshot+2024-01-11+at+10.37.45%E2%80%AFAM.png)

## Library search

When you are looking for a guide you need you can search for it by name (private name) and it should show up.

[![](https://downloads.intercomcdn.com/i/o/930890587/f30df6922d89c999f2cf7cca/Screenshot+2024-01-11+at+10.39.23%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/930890587/f30df6922d89c999f2cf7cca/Screenshot+2024-01-11+at+10.39.23%E2%80%AFAM.png)

## Library filters

If you want to find multiple guides in the library at once I would recommend our filters. Filter by:

- component type (onboarding, contextual, card, flow, tooltip, modal, banner, video gallery)
- status (live, stopped, removed, draft)
- scope (user or account)
- audience (uses the saved audiences you created to find guides that those audiences are eligible for)
- user (search by any user email to see what guide they are eligible for)
- last edited by (filter by admin user names to find guides that you edited last)

## Keeping your library updated

Often we stop or remove guides from end users resulting in a long list of guides that are no longer active.

We recommend frequent 'Marie Kondo'ing' of your library.

- You can bulk select by hovering to the left of the guide name to see a check box.
- Select the guides you are no longer using or will not need as a template in the future
- In the top right you will see bulk actions. You can delete your guides at once.
  **This is permanent, we can not restore deleted guides.**