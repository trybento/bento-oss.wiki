# Dynamic URLs & content

Some URLs in your app my have dynamic attributes that are different for every user. You can navigate to those URLs in Bento using our dynamic attributes.

You can add known user or account attribute replacements into the URL by typing
`{{`
and selecting one of the attributes in the dropdown that pops up.

[![](https://downloads.intercomcdn.com/i/o/464960958/66ef9efbdabba5b962a7516c/Screen+Shot+2022-02-14+at+9.10.10+AM.png)](https://downloads.intercomcdn.com/i/o/464960958/66ef9efbdabba5b962a7516c/Screen+Shot+2022-02-14+at+9.10.10+AM.png)

URLs are the crux of so many experiences in Bento

- Location of guides in-app
- Links in content
- CTAs

Instead of needing to change the URLs across environments for staging vs. production you can use various tools.

As an example, let’s say Acme Co has 2 environments with urls structured like:

- [`https://staging.acme.co/`](https://staging.acme.co/)
- [`https://app.acme.co/`](https://app.acme.co/)

**Wildcards**

- Add an \* to the URL to replace a changing field in the URL
- This works best for fields that are not associated with an account or user
- There is always a risk that the ambiguity of the wildcard prevents the experience from appearing consistently where you expect it
- In our example, our new URL could be
  `https://*.acme.co/`

  - This means that the guide you are launching will appear in any environment that has the Bento snippet installed and follows this URL structure

**Dynamic attributes**

- Add an
  `{{attribute/variable}}`
  to reference an attribute/variable that is associated with the user or account in the URL
- This is more reliable in ensuring the right users are seeing the right experiences in the right place
- You need to pass these attributes into Bento as part of the snippet installation or via Segment, you can see all your attributes in the
  [data tab](https://everboarding.trybento.co/data-and-integrations?tab=attributes)
- This works for data that is on the user or account level
- In our example, our new URL might look like
  `https://staging.acme.co/{{account:ID}}`

**Regex**

- If your different environments are not at the same https:// vs. http:// you can use Regex like this:
  `(http|https)://`
- For example:
  `(http|https)://(localhost:3000|other version|other path)`
- In our example, our URL might look like
  `https://(staging | app).acme.co/`
- This works great when there are finite options and they don't differ by user or account

## Placeholder URLs

When using wildcards it is more difficult to preview your content in your app, since Bento doesn't know what to replace the attribute with.

When using a wildcard in targeting, Bento will ask for a placeholder URL or an example URL of where you would want the guide to show up.

In this case, paste in the URL without any attributes or wildcards. It will only be used for previewing certain experiences.

# Account vs. user onboarding

Something quite unique to B2B SaaS is the nuance between account-level and user-level onboarding. In Bento, any onboarding checklist can be created on the user or account level.

[![](https://downloads.intercomcdn.com/i/o/652140871/fdb91245c4b776515c3f6dde/Screen+Shot+2023-01-13+at+3.11.42+PM.png)](https://downloads.intercomcdn.com/i/o/652140871/fdb91245c4b776515c3f6dde/Screen+Shot+2023-01-13+at+3.11.42+PM.png)

Account-level guides only need to be completed one time for the entire account. Progress through the guide will be synced across all users at that account. This is useful for app set-up/ configuration or super-admin onboarding.

User-level guides are shown individually to each user in an account. Users can make their own progress at their own pace. This is useful for educational or support guides to ensure every user is learning how to use the platform.

To change the scope of the guide before it is launched, navigate to the targeting tab. At the bottom of the page you can toggle between user or account level.

Once the guide is launched you can't change the scope. You can duplicate the guide and change the scope but then you would need to re-launch this new, duplicated guide.

# Troubleshooting: when end users can't see Bento

The internet is a weird place, and between browsers, ad blockers, and content security policies, a lot can go wrong.

First, make sure your targeting rules are correct and that user is actually supposed to get the guide. You can filter the Bento guide library by user to see what they are eligible for.

## You've never been able to see Bento in your app

That's likely due to Bento not being added to your Content Security Policies.
[See more here.](https://www.notion.so/trybento/Bento-installation-d860652453b34de89420a475df379a8e?pvs=4#7668887efa904642baae628731e43e50)

## You sometimes hear about end users who don't see guides

1. Check your
   [toggle visibility logic](https://everboarding.trybento.co/styles?anchor=toggle)
   . You can control when the toggle shows and when it doesn't.
2. Check that your user has the guide launched to them. You can always grab their email and
   [search for them](https://help.trybento.co/en/articles/6828641-what-guides-will-x-user-audience-get)
   . Also, head to the customers tab and search for the account to see if the guide you expect the user to see is there.
3. Check that the user matches ALL the targeting rules for the guide (account and user level). Head to the user details table (Customers --> Details) to check the attributes of the specific user.
4. If the user qualifies for the guide, the next course of action is to see whether they have particular
   **ad blockers**
   on. Disable to delete them and see if Bento guides appear (ensure you have Bento guides launched)
5. If they have no ad blockers, you can have them open dev tools (right click their app > inspect > Network tab) and check the network tab for calls to Bento. You can search for 'trybento' in the tab and look for any identify or graphql calls. If you get to this point, drop us a note and we can troubleshoot with you.

## The toggle isn't showing

Bento gives your team lots of options to control when and whether the Toggle shows. This is particularly relevant if you have it set to be a "progress ring".

- By default, the toggle is always visible, but if you're seeing it disappear, it could be that someone set it to "Show only if there are active guides"

Read more
[here](https://help.trybento.co/en/articles/6866197-sidebar-toggle-styles-and-visibility)

## Specific content not showing

_Your application's security settings_
control what kinds of rich content will show. Certain kinds of embeds are more prone to getting blocked than others. For example:

- Wisita videos
- Calendly embed

In all cases, your engineering team will need to update your Content Security Policies to allow this kind of content.
[Send them this link.](https://www.notion.so/trybento/Bento-installation-d860652453b34de89420a475df379a8e?pvs=4#7668887efa904642baae628731e43e50)

As a fallback, you can always show your video, Calendly embed, etc. as a normal link

[![](https://downloads.intercomcdn.com/i/o/692264092/c98c0a20e2d3c129f89f3363/Screen+Shot+2023-03-15+at+6.06.23+PM.png)](https://downloads.intercomcdn.com/i/o/692264092/c98c0a20e2d3c129f89f3363/Screen+Shot+2023-03-15+at+6.06.23+PM.png)

# Split testing

Bento allows users to test different kinds of activation treatments (guide types, guide styles, content differences) with super easy split testing.

If you want to try split testing let us know, it is available on our growth plan.

## Creating a split test

- Create 2 guides you want to pit against each other. They can be any form-factor or style but we recommend them trying to achieve the same goal. You can also pit one guide against accounts not getting a guide.
- Leave the guides in draft state, they can't be launched (manually or automatically) to be included in a split test.
- Navigate to the
  [split test tab](https://everboarding.trybento.co/library?tab=splitTests)
  in your guide library and `Create New'

[![](https://downloads.intercomcdn.com/i/o/715634981/f1fdfe452a1cc80bd15e1fc6/Screen+Shot+2023-04-19+at+3.15.12+PM.png)](https://downloads.intercomcdn.com/i/o/715634981/f1fdfe452a1cc80bd15e1fc6/Screen+Shot+2023-04-19+at+3.15.12+PM.png)

Like any other guide set your targeting logic and hit Launch. Every other user who logs into your app will get a different experience from the split test.

Check the high level split test analytics directly from the split test tab, but click into either guide to see more detailed results.

**Note**
: When a guide is in a split test, the template or guide bases (in customer accounts) cannot be edited. You need to pause the test to make any edits. This is to ensure data integrity.

# How to create a non-spammy experience

In order to create an effective everboarding experience across a customer's lifecycle, they have to feel like the experiences they're getting are high quality, highly relevant, and not spammy.

But we've all experiences those moments when an app inundates us with announcements of new features, followed by more announcements of upcoming marketing events, followed by more "useful" tips and tricks. Together, it can be just too much.

Here are a set of recommendations from least to most disruptive, and how we'd recommend leveraging the library of components you have with Bento.

## First: do not target to "everyone"

The first rule of not being spammy is to choose your audiences tightly. Any attributes passed into Bento directly or via our
[integrations](https://help.trybento.co/en/?q=integrations)
can help you achieve this.

You can quickly scan your targeting rules by hovering over guide names in the library. A hovercard will show you whether rules are set, or if they're targeting all users and all accounts.

[![](https://downloads.intercomcdn.com/i/o/747215803/3bd92fdf625b445844b76b0d/Screen+Shot+2023-05-22+at+11.30.38+AM.png)](https://downloads.intercomcdn.com/i/o/747215803/3bd92fdf625b445844b76b0d/Screen+Shot+2023-05-22+at+11.30.38+AM.png)

## Second: choose components thoughtfully

Bento offers a wide library of components so you can use an effective portfolio strategy, versus being constrained to just pop up messages. Here's our take on their level of disruption, as well as the complexity of design decisions that need to be made.

### Embedded onboarding, embedded cards

Disruption level: low

Design complexity: med-high

_👇Example of a card asking for feedback on more integrations, put directly onto the page_

[![](https://downloads.intercomcdn.com/i/o/746540678/ba305e91d4d7ab670ffc3caf/Screen+Shot+2023-05-21+at+6.31.29+PM.png)](https://downloads.intercomcdn.com/i/o/746540678/ba305e91d4d7ab670ffc3caf/Screen+Shot+2023-05-21+at+6.31.29+PM.png)

Users rarely (never?) complain that a page happened to have helper text. Or an empty state. Or a page had helpful content. There's something about being
_part of the the product_
instead of an overlay that evokes a different level of responsiveness from a user.

Embedded onboarding guides and cards allow you to extend your actual product and experiment with personalized messaging or CTAs.

**💡 Tip:**
Work with your product designer to designate certain parts of pages in your app for "everboarding". Eng can make empty divs to hold the place. If there's a guide that's relevant, it'll show up! If not, end users won't see anything.

### Tooltips and contextual guides launched by visual tag

Disruption level: low - med

Design complexity: med

Visual tags are similar to embedded components in that they just fit into the page. Users can hover on them and choose to "see more" and open a sidebar contextual guide, or hover on them to see the tooltip.

[![](https://downloads.intercomcdn.com/i/o/746543989/dd9f9a9b125ef959dc39c5e2/ezgif.com-optimize.gif)](https://downloads.intercomcdn.com/i/o/746543989/dd9f9a9b125ef959dc39c5e2/ezgif.com-optimize.gif)

The branding of visual tags – everything from color, shadow, radius, and icons, can be controlled in Styles.

### Floating banners

Disruption level: low - med

Design complexity: low

These are commonly used to announce an upcoming marketing event, or maintenance window. While not very intrusive, users also tend to have a "blindness" about them.

### Modals

Disruption level: high

Design complexity: low

These takeovers are effective at capturing a user's attention, but are highly disruptive.

- You can style them to be smaller, or load from part of the screen, instead of a full page takeover
- Bento helps here by automatically throttling modals that are set to "launch on page load" to 1 per user session. Read more
  [here](https://help.trybento.co/en/articles/6653546-announcement-throttling)
  .

### Tooltips launched on page load

Disruption level: high

Design complexity: med

Similar to a modal, anytime an element pops up, and requires explicit dismissal, is considered disruptive. Pay particular attention to multiple tooltips (i.e. a product tour) that can't be dismissed without requiring users to engage.

**💡 Tip:**
If you want to create a multi-tooltip experience (for example, for introducing new UI), consider only making the first one show on load.

- Parent tooltip: tell users that there's something new, and ask them if they want to see more hints/tips
- One of your calls-to-action ("Yes! show me more") can launch a "child tooltip" (i.e. tooltip #2)
- Then, you can have all other tooltips targeting "Guide received = [child tooltip]"

## Finally: Stack rank ruthlessly

Prioritizing guides among each other is actually
_required_
when launching. This way, we know how to handle situations where multiple guides are all eligible to be shown at once.

You can get a quick view of the priority across all auto-launched guides from the Guide Library.

[![](https://downloads.intercomcdn.com/i/o/747000615/0aa606e26362b0addadd9c6a/priority+guide+library.png)](https://downloads.intercomcdn.com/i/o/747000615/0aa606e26362b0addadd9c6a/priority+guide+library.png)

While this doesn't (yet) solve the problem of: "how can I control the overall number of experiences across a user's web session" we have started by ensuring that only 1 modal (usually used for feature announcements) will be shown per session (read more
[here](https://help.trybento.co/en/articles/6653546-announcement-throttling)
)...and more coming soon.

# Guide notifications & customization

Bento sends notifications for user activity on guides. This can be a powerful way to create visibility and identify users who have momentum (i.e. for product-led sales).

However, sending
_too many_
notifications will just create noise. Here’s a break-down of what happens by default, and how you can modify that behavior.

## **Guide seen**

This notification is to tell you that a user “got a guide”. It sends for:

- CYOA guides
- Onboarding guides
- Contextual guides: Sidebar and embedded

It will never send for:

- Announcements (modals & banners) or Tooltips because that gets noisy very quickly

## **Step completed**

You can also get updates when users
**complete**
a step. This is different from users who see a step but skip it. Completion is defined by you and can be manual or automated (read more here).

## Configure notifications on the guide level

- Click into any guide template from the library
- Open the 3-dot menu and choose notifications

[![](https://downloads.intercomcdn.com/i/o/930864486/b9e57f84f2338856d3b22202/Screenshot+2024-01-11+at+10.16.43%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/930864486/b9e57f84f2338856d3b22202/Screenshot+2024-01-11+at+10.16.43%E2%80%AFAM.png)

Configure notifications in the modal that opens up.

- Default notifications for
  **onboarding guides**
  are scoped to:

  - Branching step
  - Input step

[![](https://downloads.intercomcdn.com/i/o/930864616/da1ce42eb7e462162d1c3d01/Screenshot+2024-01-11+at+10.16.49%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/930864616/da1ce42eb7e462162d1c3d01/Screenshot+2024-01-11+at+10.16.49%E2%80%AFAM.png)

You can optionally enable notifications for action and info steps, but we suggest notifying/tracking only on the steps you really care about. That way, when we send a Slack (or email) you’ll know if it’s for something you care about.

Default notifications for
**Sidebar Contextual**
and
**embedded Contextual Guides**
are all or nothing

- Most contextual guides consist of action and info steps today
- Give us a shout if you want a more granular level of control!

**⚠️ We do not send notifications for announcements or tooltips because they can get quite noisy.**

## **Supported notification channels**

- Email
- Slack

Customers on the Standard plan can also subscribe to step completion events via
[webhooks](https://help.trybento.co/en/articles/6122854-webhooks-integration)
.

Notifications, by default, will be sent to the email listed in
[org settings](https://everboarding.trybento.co/settings/organization)
.

To subscribe to notifications, head to
[Organization Settings](https://everboarding.trybento.co/settings/organization)
.

- You’ll want to set a default notification email (or emails). For customers who don’t have a “CSM” associated, this is the email where guide progress updates will be set.
- This is also where error notifications (such as a video not found, or a step unable to auto-complete) will be set.

Set up your Slack integration:

- Emails can get lost, so we recommend using our
  [Slack integration](https://staging-everboarding.trybento.co/data-and-integrations)
  and sending all these updates to a dedicated public channel instead.
- That way, you can pull in colleagues as appropriate if there’s a customer of interest who’s taking key actions!

**Limitations**

By default, we don't send notifications for internal users. Internal users are users with the same email domain as your Bento account.

- This is to prevent spam.
- **When testing feel free to use an account with a non-internal email address (e.g., gmail address) or reach out to us and we can modify this setting for you.**

# FAQ: guides

## How many, or which guides should I make?

- We commonly see SaaS companies have the following 3 guide types:

  - 1 for admin setup / configuration
  - 1 for advanced admin functionality
  - 1 for end-user / general user initial path to value

- Optional guides are often about:

  - Offering different guides based on persona, team, or use-case
  - Feature-based guides about advanced functionality (learn more more on Side Quests)

## What are they key watch-outs?

- Bento doesn’t currently auto-save guide drafts, so be sure to save your guide frequently while editing.

# Keeping guides fresh and relevant

One of the biggest fears around creating guides is the overhead of keeping them relevant and up-to-date.

Here are some tips and tricks:

1. When updating a guide, we’ll ask
   **if you want to push changes to everyone**
   who has an active version of that guide today, or
   **only roll out changes moving forward.**
   If you’ve caught a typo, or a fundamental way in which users use a feature has changed, go ahead and sync changes. Otherwise, only new users really have to be caught up.
2. If an embedded video’s original version (i.e. in Loom) is ever deleted, it’ll show as a 404 error to your users. Fear not, if that ever happens,
   **we can auto-detect it and send you a notification**
   so you can swap it out for the latest.
3. In general we find users to be pretty smart – small idiosyncrasies in UI rarely throw people off – it’s the bigger changes like for entirely new features that most need maintenance.

# Bento and your app compatibility

This article covers what you need to use Bento effectively, as well as common conflicts Bento runs into.

In order to use Bento, you need:

1. A web application that your users can access using a web browser. Your application must be accessible over the internet by a URL (i.e., connected to a network)
2. The ability to install a snippet of code into that application
3. Google chrome or Brave for guide creation
   **. (Don't worry your experiences will be shown on all browsers)**

## Browser support

Building Bento guides will works across every modern browser experience, but there are some limitations when using our visual builder for placing guides in your app.

The visual builder works best with:

- Brave (with shields turned off). Read more
  [here](https://help.trybento.co/en/articles/8386998-using-the-bento-visual-builder-in-brave)
- Google Chrome

You need to download the chrome extension to use the visual no code editor. Download
[here](https://chrome.google.com/webstore/detail/bento-onboarding/mnkfhhnggknjbejmghgocgaopaockhfo)
.

We currently do not support Safari or Firefox. We recommend turning off any ad-blockers for the most seamless experience.

## Webpage support

Bento supports the following
**web applications**
:

- Javascript
- Angular
- React
- Single page apps (SPA's)

**Element selection**

- We support
  [everything](https://www.w3.org/TR/selectors-3/#selectors)
  your browser does by default. If you have any doubts, this
  [checker](https://caniuse.com/)
  will help you validate.
- We support shadow DOMs
- We "observe" the DOM changes and if there isn't a change we don't preform additional checks for the element to avoid impacting your app speed with infinite loops.

**iFrames**

- Native and 3rd party iFrames need the Bento snippet installed within it

**[Multiple products and environments](https://help.trybento.co/en/articles/6355173-install-bento-in-staging-vs-production)**

**[Dynamic URLs](https://help.trybento.co/en/articles/5979053-dynamic-urls-content)**

## Additional limitations

- Bento pop-up components do not work well on applications that use the newer CSS concept of 'Isolation'

# Chrome extension

The Bento Chrome extension is what powers our no-code visual editor. Once you have it downloaded, you'll be able to:

- Build experiences like flows and tooltips (even with AI)
- Add inline cards, onboarding checklists, and even video galleries to your app
- Add automation, such as completing a step on button click

The latest version of this extension works even if your engineers haven't yet installed the Bento snippet, making it much easier to demonstrate to your teammates what this will unlock.

This extension works best with Chrome, Brave, or any other Chromium-based browser.

Download the
[Bento extension](https://chrome.google.com/webstore/detail/bento-onboarding/mnkfhhnggknjbejmghgocgaopaockhfo)
from the Chrome store

## If your Bento snippet is installed...

The Chrome extension enables you to use our no code visual builder.

Our no code visual builder allows you to:

- Choose the location for Bento guides in your product
- Add visual tags to steps and guides
- Set-up button triggered step auto-complete based
- Use the AI flow builder

Once the extension is downloaded you don't need to engage with the chrome extension and you can use all parts of the Bento builder experience.

We recommend updating the chrome extension regularly.

## If your Bento snippet is not installed...

You can use the Bento Chrome extension to place experiences in-app and see them in-app before your snippet is installed.

- If you downloaded the extension and don't have a Bento account,
  [sign-up here](https://everboarding.trybento.co/start-trial)
  .
- Once you sign-up build any Bento experience and place it in your app.
  [Learn more here](https://help.trybento.co/en/articles/8267858-getting-started-with-bento)
  .

You can then preview or edit in your app to see the experience

If you want to launch the experience so that other folks at your company can see the experience (for review), let us know.

- Those other users will need to download the chrome extension
- We will also need to enable permissions for you to enable you to launch to others within your organization prior to snippet install.

Please note that this extension is upgraded regularly, so if you hit any issues, please report them to
**[support@trybento.co](mailto:support@trybento.co)**

### **Security and permissions**

- The Bento extension asks for permissions to read and change all your data across all websites. That's because you can use Bento to build and preview experiences even on sites where the snippet is not installed.
- **However**
  you cannot launch experiences until the snippet is installed, so the actual scope of impact is limited.

# Command center

The command center houses a range of functionality including:

- [Guide prioritization](#h_30cbc50e58)
- [Troubleshoot](#h_1d29dd7863)
  (why isn't X getting the guide?)
- [Analytics](#h_3c9b697c56)
- [Blocked accounts](#h_defd007a7d)
- [Saved audiences](#h_8bc990dcef)

What do these functions have in common? They are all guide agnostic. They are things you need to set or explore on a global level rather than a the guide level.

## Guide Prioritization

You will recognize this functionality from the targeting tab across guides. Guide prioritization needs to happen across guides. You are prioritizing them relative to one another and that is why we included prioritization in the command center.

To change priorities you must press "Edit" and then you can drag the guides and then press "Apply changes". When you apply changes, they will take effect immediately for any Live guides.

[![](https://downloads.intercomcdn.com/i/o/903752011/19d77bc97ab95f67bbc5823e/Screenshot+2023-12-07+at+12.55.21%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/903752011/19d77bc97ab95f67bbc5823e/Screenshot+2023-12-07+at+12.55.21%E2%80%AFPM.png)

**Call-outs:**

- Prioritization only impacts "disruptive" guides such as modals, tooltips, flows, and sidebar.
- Prioritization also includes inline onboarding checklists since they launch progressively. This list lets you determine the order they appear.
- Your prioritization list is the source of truth for the order in which guides will show up for your users
- Guides will only launch to those they are targeted to and prioritization will consider that.
- Bento automatically throttles modals so users will only see one modal per session.

## Troubleshoot

If you are unsure why a customer is not getting a guide you have launched, troubleshooting is for you.

[![](https://downloads.intercomcdn.com/i/o/903790057/71c893d4009550bc26d241b7/Desktop+-+89.png)](https://downloads.intercomcdn.com/i/o/903790057/71c893d4009550bc26d241b7/Desktop+-+89.png)

Choose which guide you want to troubleshoot and specify the user details to determine why that user isn't getting the guide.

[![](https://downloads.intercomcdn.com/i/o/903790120/a3519b8e4c74026cc8a820ff/Frame+50.png)](https://downloads.intercomcdn.com/i/o/903790120/a3519b8e4c74026cc8a820ff/Frame+50.png)

There are various reasons why a user may not be getting the guide (it hasn't been launched, or has been stopped / removed, the targeting rules don't match, etc.). We are building out this functionality constantly.

We will provide an explanation where possible as well as recommendations, shown below.

[![](https://downloads.intercomcdn.com/i/o/903785923/7be2a3552f17fe73f9a4df10/Screenshot+2023-12-07+at+1.22.03%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/903785923/7be2a3552f17fe73f9a4df10/Screenshot+2023-12-07+at+1.22.03%E2%80%AFPM.png)

If we aren't able to figure out why your user doesn't have the guide don't hesitate to reach out and we can live debug with you.

## Analytics

This information used to be a standalone page. We simply moved it into the command center.

### Overall

In the top level Analytics page you can see a summary of guides launched over the past 30 days.

[![](https://downloads.intercomcdn.com/i/o/744731579/6539946192025a173ec5b52b/Screen+Shot+2023-05-18+at+10.38.24+AM.png)](https://downloads.intercomcdn.com/i/o/744731579/6539946192025a173ec5b52b/Screen+Shot+2023-05-18+at+10.38.24+AM.png)

To drill in, you'll see summary tables grouped by guide type. This data is for the lifetime of the guide. You'll also see the ability to export this data by CSV, or click into any guide's name to see detailed Guide Analytics.

**Multistep checklist guides show:**

- User viewed: Number of users who have seen the guide
- Number engaged: Number of users who have completed at least 1 step in the guide
- Avg steps completed: Of users who engaged, on how many steps did they complete

**Single step guides**
(Announcements, tooltips, and embedded components) show:

- Users viewed
- Number engaged
- % dismissed: Number of users who dismissed / number of users viewed

## Blocked accounts

Blocked accounts functionality was ported over to the command center from the organization settings.

[![](https://downloads.intercomcdn.com/i/o/903752960/8feb1387c243316cc62de4cb/Screenshot+2023-12-07+at+12.56.04%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/903752960/8feb1387c243316cc62de4cb/Screenshot+2023-12-07+at+12.56.04%E2%80%AFPM.png)

[Read more about it here](https://help.trybento.co/en/articles/8011209-account-level-blocking)

## Saved audiences

Saved audience functionality was ported over to the command center from the guide library.

[![](https://downloads.intercomcdn.com/i/o/903753414/e374702f6ae0c4f5599df0f4/Screenshot+2023-12-07+at+12.56.24%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/903753414/e374702f6ae0c4f5599df0f4/Screenshot+2023-12-07+at+12.56.24%E2%80%AFPM.png)

[Read more about it here](https://help.trybento.co/en/articles/6739425-saved-audiences-re-usable-segments)

# How to find account and user attributes

Any attribute data passed to Bento about an account (aka Customer) or user can be seen in Bento. This is really helpful when you want to:

- double check the values that a given customer has
- troubleshoot why a user is or isn't matching a guide's targeting rules

## Finding Account attributes

In the customers tab, search for the account by name or ID. This would be the unique ID passed into Bento for each account.

- Click on the account name

[![](https://downloads.intercomcdn.com/i/o/976069545/6eb9812a7213cb0aa93406ea/Screenshot+2024-02-27+at+5_09_24%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/976069545/6eb9812a7213cb0aa93406ea/Screenshot+2024-02-27+at+5_09_24%E2%80%AFPM.png)

In the kebab menu, click view attributes.

[![](https://downloads.intercomcdn.com/i/o/976069704/ea4ef709678c97dfab795328/Screenshot+2024-02-27+at+5_10_27%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/976069704/ea4ef709678c97dfab795328/Screenshot+2024-02-27+at+5_10_27%E2%80%AFPM.png)

## Finding User attributes

Once you're in the account view, you can search for a user by
**name, email or ID**

[![](https://downloads.intercomcdn.com/i/o/976069804/e66dc4c52a82ff948c7b2acc/Screenshot+2024-02-27+at+5_09_49%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/976069804/e66dc4c52a82ff948c7b2acc/Screenshot+2024-02-27+at+5_09_49%E2%80%AFPM.png)

You can also click on any of the user names in the list, and get taken to their details page which will show their attributes (and that of the account)

[![](https://downloads.intercomcdn.com/i/o/976069852/0c79339da83f3c9baf283226/Screenshot+2024-02-27+at+5_09_58%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/976069852/0c79339da83f3c9baf283226/Screenshot+2024-02-27+at+5_09_58%E2%80%AFPM.png)
