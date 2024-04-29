# Announcement throttling

One of the hardest things to manage as you scale is the number of concurrent activation experiences.

In most companies, PMs have to meet regularly and horse-trade so one PM turns off a flow and another can turn one on. Otherwise you're met with screenshots of miffed customers who get modals on modals, or one after the next.

## Bento's throttling logic

Bento reduces this likelihood by throttling modals and banners 1x user session, unless it's explicitly launched via a CTA. Let's look at two scenarios:

### Scenario 1

1. PM 1 announces a new feature targeted to all users on any page.
2. PM 2 announces a new feature on page url = settings for users where role = admin

All else equal, Modal #2 is launched at a higher priority than Modal #1

#### User A

Let's say an admin user shows up and lands on the homepage. Voila! They get Modal 1.

Then they navigate to Settings.

- In this session, they won't get the second modal but the next time they log in, they will

#### User B

Now let's say a different admin user logs in and goes straight to Settings. Since the modal targeting Settings is prioritized higher, the user will get that modal.

As they navigate around the app, have no fear, they won't be bombarded with that other Modal 1 (until their next session)

### Scenario 2

1. PM 1 announces a new feature targeted to all users on any page. One of the CTAs on this modal is to kick off a 2-step product tour where the final experience is
   _another modal._
2. PM 2 announces a new feature on page url = settings for users where role = admin.

All else equal, Modal #2 is launched at a higher priority than Modal #1

#### User A

Let's say an admin user shows up and lands on the homepage. Voila! They get Modal 1.

- They opt into the tour. Because each step of the tour only continues on click, the user gets the final modal.

Then they navigate to Settings.

- In this session, they won't get the second modal but the next time they log in, they will

#### User B

Now let's say a different admin user logs in and goes straight to Settings. Since the modal targeting Settings is prioritized higher, the user will get that the Settings modal.

As they navigate around the app, they still won't get the other modal and tour until their next session.

Note: If you want to launch multiple modals back to back you can use a
[CTA](https://help.trybento.co/en/articles/6476679-launch-guide-cta)
to launch the second modal from the first.

# How to prioritize guides

In order to build successful "everboarding" end-users must feel like their activation experiences are thoughtful and not spammy.

For Growth and Product teams, however, it's easier said than done. There are often multiple teams building and launching experiences, and coordination is expensive.

Here, we'll review the controls you have today, as well as a peek into the controls you'll have in the future.

# #Guides must be prioritized at launch

When setting guides to auto-launch, you
**must**
set a priority relative to all other guides.

- By default, a guide is slotted into the
  _lowest_
  priority rank. If you believe your guide should rank higher, you can drag it higher.
- Guides that are manually launched from the customers table will respect the priority set at the template level.

[![](https://downloads.intercomcdn.com/i/o/745533756/45f3a626bca97c6f1ac4905b/Screen+Shot+2023-05-19+at+10.47.46+AM.png)](https://downloads.intercomcdn.com/i/o/745533756/45f3a626bca97c6f1ac4905b/Screen+Shot+2023-05-19+at+10.47.46+AM.png)

## Command center

You can always review the priority of live guides, as well as make edits from within the Command Center.

To see relevant details about a guide, hover over its name

[![](https://downloads.intercomcdn.com/i/o/916770040/e980551f5f8a1e3c8204cc9f/Screenshot+2023-12-22+at+3.05.54%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/916770040/e980551f5f8a1e3c8204cc9f/Screenshot+2023-12-22+at+3.05.54%E2%80%AFPM.png)

## Call-outs

### **If you have a live onboarding guide, the sidebar will animate open to make the user aware of it one time**

- This happens because Onboarding are
  _generally_
  more important than a new feature or marketing announcement
- This is also to ensure your users are aware of the sidebar, and the kinds of experiences that can be found there.
- This only happens once. If it is important to you that the sidebar
  _never_
  auto-animates open, please let us know and we can turn it off for you.

### Announcements are throttled to one per session

We only allow 1 modal to appear per user web session to avoid spam. You can read more
[here](https://help.trybento.co/en/articles/6653546-announcement-throttling)
.

- Modals that are launched
  _explicitly_
  (i.e. when an end-user clicks a button that launches a modal) are not included in this throttling. Read more about
  [launch CTAs here](https://help.trybento.co/en/articles/6476679-launch-guide-cta)
  .
- We plan on adding more throttling controls in early 2024.

### When an end-user is in the middle of a flow, we will not interrupt them

When creating a product tour, or a multi step contextual guide that goes to different pages, we want to ensure your user isn't interrupted.

- Even though other guides may be prioritized to launch on a certain page, they won't just pop-up and interrupt the user.
- When the user ends their journey, either by completing or dismissing it, then the next highest priority guide will be shown.

# Overview: targeting & segmentation

## What is Targeting & Segmentation?

Targeting (on user segments) is a way to make sure only the most relevant users are getting the guide or announcement you're making. Common examples include:

- Only targeting users who are "not new" for any new feature announcements
- Only targeting users who are admins
- Only targeting companies that are on the "Starter" plan

## What methods does Bento support?

You can segment (we call it targeting) based on:

### Any data that you pass into Bento

- For example, directly via the Javascript snippet that is installed

- That includes createdAt, name, and frequently info like "role" or "plan"

### Any data that you pass into Bento via data platforms like Segment

- This data has to be instrumented by your team, but if you're using Segment, we have an integration that makes passing it is very easy.
- That often includes things like "number of tours made"

### 1st party data that Bento stores for you

- For example, the choices/answers a user selected in response to a Branching question

- If you ask them a question on their role or use case, you can use this down the line for further targeting.

## How do you set this up?

Once you've passed data into Bento, you can explore the available attributes in the
[attributes tab.](https://everboarding.trybento.co/data-and-integrations?tab=attributes)

[![](https://downloads.intercomcdn.com/i/o/554712107/1802357f1984fac48a059ba6/Data+attributes.png)](https://everboarding.trybento.co/settings/organization?tab=data)

When you're ready to launch a guide, the Targeting sub-tab in each guide will allow you to build rules that target accounts (companies) and users.

**Key watch-outs:**

- You can set the relationship between the account rules to
  **_and_
  (all)**
  or
  **_or_
  (any)**
  . This is also true for user-level rules.
- If both account level rules and user level rules are set, they will have an
  _and_
  relationship between them.

[![](https://downloads.intercomcdn.com/i/o/554712926/45fb11fcc78de803c88464ae/Targeting+subtab.png)](https://downloads.intercomcdn.com/i/o/554712926/45fb11fcc78de803c88464ae/Targeting+subtab.png)

# Target guides using arrays of attributes

In most cases, user and account attributes are passed into Bento as an individual value, for example:

```
role = admin
```

However, certain attributes are sometimes easier to sent as an array. For examples, what features a customer has.

```
featureSet = ["featureA", "featureB", "featureC"]
```

Bento supports attribute arrays for
**strings**
and you can use them in guide targeting. Like with all other attributes, select it from either the account or user targeting rules, and choose from the following operators:

[![](https://downloads.intercomcdn.com/i/o/648453459/77b7d624a1197be08e810c98/Screen+Shot+2023-01-08+at+9.53.17+PM.png)](https://downloads.intercomcdn.com/i/o/648453459/77b7d624a1197be08e810c98/Screen+Shot+2023-01-08+at+9.53.17+PM.png)

- **Has any of:**
  launch a guide to a user so long as they have this attribute, regardless of what other attributes in this list they have.
- **Has all of:**
  only launch a guide to a user who has all of the following attributes. Here you should probably have more than one attribute in the rule.
- **Has exactly:**
  only launch a guide to a user who has exactly this / these attributes. No more, no less.
- **Has none of:**
  this is an exclusion list. For example, launch a guide to all users except those that have this specific attribute, etc.

To use this, you need to pass attributes into Bento in the form of an array. This means a user or account would need to have multiple values assigned to them. You can check the data type of the attribute from the
[data and integrations page](https://everboarding.trybento.co/data-and-integrations?tab=attributes)
in Bento.

The type should be a 'text list' for array attributes.

[![](https://downloads.intercomcdn.com/i/o/829891227/7c981f1810353379bf25830d/Screenshot+2023-09-13+at+11.12.42+AM.png)](https://downloads.intercomcdn.com/i/o/829891227/7c981f1810353379bf25830d/Screenshot+2023-09-13+at+11.12.42+AM.png)

This feature is behind a feature flag. Let us know if you want to try it out.

# Saved audiences - re-usable segments

If you have many guides that are going to the same audience, you can save the audience and re-use it across guides. Why?

- To create consistency across how people at your company target users
- To make it faster to target the same group of users

FYI you can also tag a group of users via CSV import, but that tends to be for one-off cases.

---

## Creating a saved audience

You can create a new audience from 2 places in Bento.

**Command center:**
From the audiences
[tab](https://staging-everboarding.trybento.co/command-center?tab=audiences)
, press 'Create new...' to build a new audience.

[![](https://downloads.intercomcdn.com/i/o/1002214676/a9b161f4baa7e33c149a2f49/Screenshot+2024-03-25+at+4_23_00%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002214676/a9b161f4baa7e33c149a2f49/Screenshot+2024-03-25+at+4_23_00%E2%80%AFPM.png)

**Template targeting tab:**
When you are editing the targeting rules of any template you can also save an audience using the drop down attached to the targeting rule 'save' button.

[![](https://downloads.intercomcdn.com/i/o/1002215846/1806ea04f069396234107bde/Screenshot+2024-03-25+at+4_22_45%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002215846/1806ea04f069396234107bde/Screenshot+2024-03-25+at+4_22_45%E2%80%AFPM.png)

## Using saved audiences

### For guide targeting

From the targeting tab of a template, you can choose to target a guide with previously saved audiences or one-off rules.

[![](https://downloads.intercomcdn.com/i/o/1002222295/6b84126e2050731ac96f9790/Screenshot+2024-03-25+at+4_30_46%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002222295/6b84126e2050731ac96f9790/Screenshot+2024-03-25+at+4_30_46%E2%80%AFPM.png)

If you choose to use an audience, select one from the drop-down list. If you hover over the name you will see the details of the audience and the link to edit it.

[![](https://downloads.intercomcdn.com/i/o/1002222357/2b5a725a17374f22e3cc224d/Screenshot+2024-03-25+at+4_30_38%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002222357/2b5a725a17374f22e3cc224d/Screenshot+2024-03-25+at+4_30_38%E2%80%AFPM.png)

### Editing a saved audience

If you edit a saved audience, the change will propagate across all guides that use that saved audience.

- Head to the Audiences
  [table](https://everboarding.trybento.co/command-center?tab=audiences)
  in the Command center
- Choose the audience you want to edit and press the audience name
- From here you can edit the audience name and the targeting rules.
- **You can also see a list of all the guides using the audience**
- Upon saving your edits you will also see the updated audience size

### To see guides that target this audience

You can click into the audience from the audiences tab and see a list of all the guides that use that specific audience.

You can
[filter guides](https://help.trybento.co/en/articles/6828641-filter-guides-by-user-saved-audience)
by saved audiences to quickly see how many experiences a cohort is getting. This is a great way of managing and reducing spam!

[![](https://downloads.intercomcdn.com/i/o/1002226744/9ad6d54ad1606e6f79ae48eb/Screenshot+2024-03-25+at+4_37_11%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002226744/9ad6d54ad1606e6f79ae48eb/Screenshot+2024-03-25+at+4_37_11%E2%80%AFPM.png)

### Duplicate or delete

You can duplicate saved audiences to create other similar audiences from the audiences table. The 3-dot menu next to the audience's name gives you this option.

[![](https://downloads.intercomcdn.com/i/o/1002228234/a13a65e79804298f0c0eae6b/Screenshot+2024-03-25+at+4_37_49%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/1002228234/a13a65e79804298f0c0eae6b/Screenshot+2024-03-25+at+4_37_49%E2%80%AFPM.png)

You can also permanently delete the audience.

If you delete the audience, templates that are using that audience will simply keep the same rules in the "one-off rules" targeting. It will not stop those guides from launching.

[![](https://downloads.intercomcdn.com/i/o/616714088/1117016c8971856c57f27306/Saved+audience+rules.png?expires=1711399655&signature=d8dacb7fb0bc95e833ba84a26075d2b921f5e33f70492a119fe2ff9fd4c075d0)](https://downloads.intercomcdn.com/i/o/616714088/1117016c8971856c57f27306/Saved+audience+rules.png?expires=1711399655&signature=d8dacb7fb0bc95e833ba84a26075d2b921f5e33f70492a119fe2ff9fd4c075d0)

## Callouts

- We do not currently support the ability to see a list of users per audience
- You can see the guides that the audience is eligible for in the guide libraries tab

# Guide eligibility: what guides will X user/audience get?

It's easy for guides to build up, especially as different teams start launching announcements or nudges. We've all had that moment when someone logs in as a new user and is suddenly met with pop-up on pop-up.

One way to combat this spam is to make it really easy to see what guides an audience – or even a specific user – is eligible for.

## How to filter guides

In the
[Bento Guide Library,](https://everboarding.trybento.co/library?tab=guides)
you can filter guides by
**Saved Audience**
or
**User**

[![](https://downloads.intercomcdn.com/i/o/756915639/d6cc9a11d6c55e59e3baf449/Screen+Shot+2023-06-05+at+1.49.02+PM.png)](https://downloads.intercomcdn.com/i/o/756915639/d6cc9a11d6c55e59e3baf449/Screen+Shot+2023-06-05+at+1.49.02+PM.png)

Filtering for an audience will show you the list of guides that the chosen audience will receive or could receive (if in draft state).

Filtering for a specific user will show you the guides that the individual will receive.

**Note you can't filter by audience AND user at the same time, only one at a time.**

## What do you do if there are too many guides?

1. Rearrange the priority of guides so the most important ones are shown first
2. Sunset announcements! This is the biggest culprit of spam. You can always
   [schedule announcements to auto-pause](https://help.trybento.co/en/articles/6213880-guide-launch-duration)

# Account-level blocking

You may have some customers who have made it clear they don't want any pop-ups or guides in their instance of your app.

With Bento, we make it easy for you to block certain accounts on the global level to ensure they don't accidentally get a guide.

## How to add blocked accounts

1. Navigate to your Command Center and the
   [Blocked accounts tab](https://everboarding.trybento.co/command-center?tab=blocked%20accounts)
2. Add accounts you want to block.
3. You may remove accounts from the block list, but previously removed guides will not automatically reappear.

[![](https://downloads.intercomcdn.com/i/o/964709272/94dc110105c8d5b0293a3f5e/Screenshot+2024-02-15+at+3_43_10%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/964709272/94dc110105c8d5b0293a3f5e/Screenshot+2024-02-15+at+3_43_10%E2%80%AFPM.png)

## What happens to blocked accounts?

1. All guides will be removed from blocked accounts.
2. You will no longer be able to launch guides manually to that account, or pick them from the list of accounts in targeting rules
3. You'll see a list of blocked accounts in template targeting rules to remind you (and others) of it.

[![](https://downloads.intercomcdn.com/i/o/964709311/674014b964dac76d2c64f68b/Screenshot+2024-02-15+at+3_43_26%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/964709311/674014b964dac76d2c64f68b/Screenshot+2024-02-15+at+3_43_26%E2%80%AFPM.png)

# Auto-launch: set your guides live

When you're ready to have guides automatically created and launched when new users match the targeting criteria, you'll want to set that guide to "auto-launch".

[![](https://downloads.intercomcdn.com/i/o/500979809/c6a9b73a4188588412dd2fa8/Screen+Shot+2022-04-21+at+4.02.41+PM.png)](https://downloads.intercomcdn.com/i/o/500979809/c6a9b73a4188588412dd2fa8/Screen+Shot+2022-04-21+at+4.02.41+PM.png)

### Targeting guides

- Guides can be targeted to all or some accounts and users. You can use any attributes that are passed into Bento (i.e. createdAt, role, etc).
- You can see what attributes are passed in by selecting “some accounts” or “some users” and clicking into the attribute dropdown.
- To add new attributes, ask an engineer to pass in additional attributes, or use an integration like Segment
- After defining the attributes on a user, click Next in order to save.

### Managing the order of guides launched to a user

[![](https://downloads.intercomcdn.com/i/o/500981228/3ac62ca153c75aa0f9535f21/Screen+Recording+2022-04-21+at+04.06.43+PM.gif)](https://downloads.intercomcdn.com/i/o/500981228/3ac62ca153c75aa0f9535f21/Screen+Recording+2022-04-21+at+04.06.43+PM.gif)

- Bento always shows you all guides that are LIVE as well as the template you are editing. You can drag them into the order that makes most sense.
- No worries if each guide is targeting a different user-type. You can still create an order so in case a user matches multiple guides, we’ll make sure they get the right one first.

### 💡 Tips & tricks for guides that are auto-launched

- You can always pause auto-launching by clicking “Stop launching" in the top right of the guide editor

  - This will only stop new users from getting the guide, existing user will get the guide
  - If you want to delete a guide for a certain customer, head to their account in Bento and manually delete the guide from their account
  - If you want the guide to delete for users who don't meet the targeting rules anymore, it will by default, we call this
    [guide obsoletion](https://help.trybento.co/en/articles/6963461-guide-obsoletion)
    .
  - You can always delete or archive the guide for all users as well, from the guide library

## Removing launch guides from users

If a user has a guide and you want them to be “done with it”, you can:

- Stop the guide. This will prevent it from launching to any NEW users
- Or, for an account guide, you can complete steps on behalf of that customer. Just click into the Customer, find the relevant Guide, and click the checkboxes related to the steps that are intended to be completed.
- Change the targeting rules to explicitly exclude a certain customer
- Remove the guide from all customers (this is like archiving the guide, it will persist the data but to re-launch you will need to duplicate the guide)
- Delete the guide from all customers (this is permanent, removes all data, and is irreversible)

# Schedule guides

At this point you know about
[auto launching](https://help.trybento.co/en/articles/5839169-auto-launching-guides)
and
[manually launching](https://help.trybento.co/en/articles/5853142-manually-launching-guides)
.

We now offer a variation on auto launching that allows you to schedule when you want to launch and pause your guide. You can choose any date in the future to schedule your guide to launch and then similarly schedule a pause in the future.

**But don't worry you can still immediately launch and pause should you want to!**

[![](https://downloads.intercomcdn.com/i/o/515995927/5edc9d8b33107219132889d1/Screen+Shot+2022-05-19+at+10.44.34+AM.png)](https://downloads.intercomcdn.com/i/o/515995927/5edc9d8b33107219132889d1/Screen+Shot+2022-05-19+at+10.44.34+AM.png)

## So how does this work?

When creating a guide (checklist or announcement) you can control the guide duration under the targeting tab.

In the "Duration" section, you can then choose one of the following for guide launch:

- Immediately
- On a specific date

For pausing your guide, you have the following options:

- When I pause this guide
- On a specific date

Press Schedule Launch to schedule the guides to launch as specified. Pressing Launch will override your duration rules.

## Keep in mind...

- Scheduled launch's will trigger at midnight on the selected day and Scheduled pause's will trigger at 11:59pm on the selected day.
- Scheduling a launch / pause will also save all changes you made to the guide.
- Any subsequent changes to the guide copy, targeting, and other settings can be saved and will be captured for the scheduled launch, even if you change the scheduled launch date.

Note: This will not delete the guide from users after the set date it will only stop launching to new users

# Stop launching guides

If you auto-launched a guide and you don't want any
**new users or accounts**
to get the guide you can stop the guide. This is particularly helpful when:

- You don't want a feature announcement modal to keep showing for new users
- When you have a new version of an onboarding guide but want old users to still retain their original version.

If you want to
**remove the guide from all users**
, you can
**archive**
the guide. This also means that any users in the middle of a guide will have it removed.

## Archiving a guide

To archive a guide you can click into the template and from the 3-dot menu in the top right choose the option "Remove from all users".

[![](https://downloads.intercomcdn.com/i/o/974768930/a03cc0a8eae9fd2cb81c170f/Screenshot+2024-02-26+at+3_25_28%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/974768930/a03cc0a8eae9fd2cb81c170f/Screenshot+2024-02-26+at+3_25_28%E2%80%AFPM.png)

[![](https://downloads.intercomcdn.com/i/o/974768954/f85e49ba22a2a5672825eccd/Screenshot+2024-02-26+at+3_25_34%E2%80%AFPM.png)](https://downloads.intercomcdn.com/i/o/974768954/f85e49ba22a2a5672825eccd/Screenshot+2024-02-26+at+3_25_34%E2%80%AFPM.png)

You can also select multiple guides from the guide library and select "Remove from all users" from the actions menu in the top right.

## Who can still see a "Stopped" guide?

- Users who have already seen the guide (logged in and viewed the guide) will
  **continue to have the guide.**
  It will be accessible from their Resource center.
- Any user who hasn't logged in since the guide was launched will
  **not get the guide**

[![](https://downloads.intercomcdn.com/i/o/886498558/c6a7454925fe1f67cfe4d54a/Screen+Shot+2023-11-17+at+9.44.56+AM.png)](https://downloads.intercomcdn.com/i/o/886498558/c6a7454925fe1f67cfe4d54a/Screen+Shot+2023-11-17+at+9.44.56+AM.png)

When you stop launching, you will be asked if you want to remove from existing users. This functions the same as archiving the guide.

# Remove guides: targeting stops matching

Often guides are launched for users that started a trial or are new to the app. You may want that guide to disappear after they get promoted to a paid customer (for example).

With guide obsoletion, if a user no longer meets the targeting rules the guide will disappear for them.

- This is true for all guide types but is most relevant for empty states (embedded cards) and onboarding checklists.
- If a user's attributes change so that they
  _qualify again_
  and match a guide's targeting again, the guide will reinstate for them.

## Use cases

A common use case for this is
**upsell / cross-sells**
or new user onboarding.

When a guide becomes obsolete you can still see the analytics for the guide and it will appear in the customer table with an 'Obsolete' label. This means that users are not seeing the guide.

If you don't want guides to disappear for users unless they are completed let us know, and we can turn this functionality off for you (meaning guides only disappear on completion).

Read more about other guide states
[here](https://help.trybento.co/en/articles/6812884-guide-states)
.

# Deleting guides

When deleting guides you first need to decide if you want to delete for specific customers or if you want to delete the guide entirely (for all customers, forever)

## Deleting guides for specific customers

You can delete guides from a specific customer WITHOUT deleting the guide template that is used by many other customers.

[![](https://downloads.intercomcdn.com/i/o/496710736/81b06b77068d95274be3456b/customer+delete.gif)](https://downloads.intercomcdn.com/i/o/496710736/81b06b77068d95274be3456b/customer+delete.gif)

1. Open the
   [customers](https://everboarding.trybento.co/customers)
   tab and choose a customer
2. Open the menu next to the guide and choose Delete guide, a modal will pop up to confirm
3. By selecting "Permanently delete" it will remove the guide for all users at the customer but you can
   [manually](https://help.trybento.co/en/articles/5853142-manually-launching-guides)
   add the guide back as needed

## Delete guide for all customers (and delete the template)

If you no longer want to use a guide and you want it to be removed from every customer you need to delete the guide template.

**This is a permanent deletion method, once the guide template is deleted you cannot retrieve it again.**

1. Open the
   [guides](https://everboarding.trybento.co/library)
   library, identify the guide you want to delete
2. Open the menu next to the guide name and choose "Delete guide", a modal will pop up to confirm
3. By typing DELETE and selecting "Permanently delete" it will remove the guide for all customers and delete the guide template permanently

[![](https://downloads.intercomcdn.com/i/o/496740561/a7442aba81f411ddb8a1c3a8/permanent+delete.gif)](https://downloads.intercomcdn.com/i/o/496740561/a7442aba81f411ddb8a1c3a8/permanent+delete.gif)

Note: You can also delete guides when you are editing them, the confirmation modal requiring you to type DELETE will still pop up.

**WARNING**
: In all cases, deleting guides will also delete the analytics and data associated with it (per customer AND globally)

- You can download the data via CSV to avoid losing it.

# Guide expiration

A core benefit of inline onboarding experiences or upsell experiences is that a user can access it repeatedly until they’re done. But some users just aren’t going to engage or find the form factor useful. How do you remove UI experiences that aren’t adding value?

In addition to scheduling when a guide is paused (i.e. no new users are added to it), Bento allows you to choose when a guide should be
_hidden._
The guide’s analytics won't be deleted, but the end user will no longer see it when they log into your app.

## **How to set it up**

In the Targeting tab of each guide, you can choose the duration of a guide: when does it go live, when does it stop getting launched, and when should it be hidden.

**By default, guides will be hidden 2 months after a user first gets it.**

### Adapt defaults to your use-case

**Hide guides only when completed**

- This is most appropriate for critical, blocking onboarding steps

**Hide guides based on last step completion**

- This is a variation of "time since user got the guide" and effectively "resets" the clock whenever the user completes a step
- Therefore users who get a guide but never complete any steps will still have the guide hidden based on time since they got the guide
- Auto completed steps also count towards step completion!

**Modify the amount of time before a guide is hidden**

- For example, 2 months might not be the right amount of time if you know that users are generally ramped up faster

### Application for different guide types

This mechanic is valid for the following guide types:

- Onboarding checklist guides
- Tooltips
- Cards

This is not relevant for:

- Announcements (modals & banners) because they are ephemeral
- Sidebar contextual guides, because users may need that additional guidance when they're ready to adopt a certain feature, and not just when they first “got it”

# Testing your guides

## QA'ing the guide experience

### Preview:

The best way to get a sense for how your guide will look & feel is to preview the guide. Preview can be found in a tab or next to the content for each Bento guide. It will reflect how the guide will look in your app.

- Note: previews do not have the full styling of your Bento component when it is in-app because we inherit so many styles, but it is a quick way to get a feel. (E.g, fonts will look different in some cases)

### Targeting and testing:

We recommend launching your first guide to a test account in your own app that you have access to.

- **⚠️ This requires the snippet be installed**
- Verify that data is passing in correctly by going to the Customers page and seeing the test account you want to use show up (as well as any other customer accounts)

[![](https://downloads.intercomcdn.com/i/o/665529670/a052c45ee2c3496c0edcf287/Screen+Recording+2023-02-03+at+10.24.53+AM.gif)](https://downloads.intercomcdn.com/i/o/665529670/a052c45ee2c3496c0edcf287/Screen+Recording+2023-02-03+at+10.24.53+AM.gif)

- Navigate back to the guide you want to launch and set the targeting rules.

  - **Control who gets the guide (this will likely look like you launching to a handful of internal accounts to test with)**
  - **And where the guide lives in your app**

- Once launched (press the launch button in the top right) you will be able to see your guide in your product

### Template resetting

From any guide in Bento, you can reset it such that anyone with the guide will be able to start from scratch.

Resetting is handy for testing but we do not recommend using it beyond QA.

Choose your guide from the guide library and then use the three dot menu to choose "Reset". You can also use bulk actions to reset many guides at once in the guide library.

[![](https://downloads.intercomcdn.com/i/o/829001169/cf4cc86250027b26f2b4c766/Screen+Shot+2023-09-12+at+4.40.42+PM.png)](https://downloads.intercomcdn.com/i/o/829001169/cf4cc86250027b26f2b4c766/Screen+Shot+2023-09-12+at+4.40.42+PM.png)

You can also reset guides on a per account basis.

- From the
  **[Customers page](https://everboarding.trybento.co/customers)
  pick the account**
  you wish to reset guides for.
- Click "Manage guides" to see all the guides for that account
- From the drop down in the top right corner, choose "Reset all"

[![](https://downloads.intercomcdn.com/i/o/829001999/33d534a48dc6dabcfb1095b2/Screen+Shot+2023-09-12+at+4.43.36+PM.png)](https://downloads.intercomcdn.com/i/o/829001999/33d534a48dc6dabcfb1095b2/Screen+Shot+2023-09-12+at+4.43.36+PM.png)

### Manual launch

If you want to launch guides to one account, we call this manually launching.

- Click “Manage guides" and then "Add guide” and select the guide you want.
- Press launch and the guide will be active for the select users and account

Then, log into that account and take your own guide for a spin!

- You can come back to that Customer’s page, click into Guides, select the guide you launched, and see details like steps viewed and completed

- You can easily delete for this account and relaunch as needed using the 3 dot menu next to the guide name. We know when testing you may want to do this multiple times so feel free to
  [reset guides](https://help.trybento.co/en/articles/6699099-reset-guides)

Once this looks good to you, feel free to set
[live](https://help.trybento.co/en/articles/5839169-auto-launch-set-your-guides-live)
for other customers, or even set it to automatically launch for all new users and customers that fit your targeting criteria.

# Re-launch guides for specific accounts

When testing your Bento guides, you typically launch them to a specific internal account to see what the end-user experience looks like. You will click through the guide to see how different interactions work; in some cases, you may even complete the guide, which could make it disappear.

Bento makes it easy for you to give yourself a 'fresh' experience. You can either reset all the guides for an account or just a specific guide.

1. Navigate to your customer account from the
   [customer's section](https://everboarding.trybento.co/customers)
   in Bento.
2. Select the account you are using for testing
3. Click Manage guides
4. Open the 3-dot menu next to the guide you want to reset and press Reset
5. You can also 'Reset all' guides for that customer from the Actions menu in the top right

[![](https://downloads.intercomcdn.com/i/o/963438576/d45ac612b918cfd306517859/Screenshot+2024-02-14+at+11_54_22%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/963438576/d45ac612b918cfd306517859/Screenshot+2024-02-14+at+11_54_22%E2%80%AFAM.png)

[![](https://downloads.intercomcdn.com/i/o/963438378/bf16a2778025fdf58050bbcd/Screenshot+2024-02-14+at+11_54_35%E2%80%AFAM.png)](https://downloads.intercomcdn.com/i/o/963438378/bf16a2778025fdf58050bbcd/Screenshot+2024-02-14+at+11_54_35%E2%80%AFAM.png)

This will reset the guide(s) launched to the account, starting them from scratch, with no completed steps.

**Key call-outs:**

- only works at the customer/account level
- account must have < 5 guides
- this will not work if there are too many users with guides in that account
- this does not reset announcement throttling
- guide stats will take a little longer to reset
