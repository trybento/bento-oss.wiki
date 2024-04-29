# Getting started with Bento

At a high level, 4 things will need to happen for you to really see the magic of Bento:

1. **You should build a guide or embedded card.**
   - You can build a tour, or an announcement modal, but the coolest part of Bento (that no one else has), are the onboarding checklists and embedded cards you can add to your app.
   - Read more
     [here](https://help.trybento.co/en/articles/5853109-guide-overview)

2. **An engineer will need to install the Bento javascript snippet and deploy it.**
   - You don't need this to happen before you start building and previewing your guides!
   - But you
     _do_
     need this to happen before you can place Bento guides into a page, or launch guides to yourself.
   - Read more in our
     [docs](http://docs.trybento.co)

3. **Download our
   [chrome extension](https://chrome.google.com/webstore/detail/bento-onboarding/mnkfhhnggknjbejmghgocgaopaockhfo)**
   1. This will enable you to place experiences in your product. Read more
      [here](https://help.trybento.co/en/articles/8392719-chrome-extension)
      .

4. **Set up your styles to match your app's brand.**
   - Bento inherits fonts, sizes, etc from your app, but do you want to show a progress ring for your toggle? Do you want the sidebar collapse icon to be a chevron or an "x"? That's all up to you.
   - You can instantly preview all style changes from within Bento.
   - Read more
     [here](https://help.trybento.co/en/articles/5839173-set-your-global-style-settings)

# Installing Bento's snippet in your app

See our detailed installation docs:

[Installation documentation](http://docs.trybento.co/)

## Key data to pass in

### Account

`account`
: this represents the customer or company. Passing in this data allows you to:

- see performance grouped by the company in Bento
- launch personalized guides for users at a particular company

To pass in account identifying information, you will want to send in unique ids that represent the company. In your codebase, that might be called
`accountId`
,
`orgId`
,
`companyId`
,
`groupId`
.

Along with that, please pass in a human readable name like
`AcmeCo`
or
`PiedPiper`
for each, so that Bento users can identify which company is which.

**Common mistakes:**
this is not
_your_
domain or id. This is the id of
_your customers._

### Account user

`accountUser`
: this represents an individual who is using your app, and might be engaging with a Bento guide. Passing in this data allows you to:

- see performance by the user
- get notifications about the user's progress

To pass in
`accountUser`
identifying information, please send in a unique id that represents an individual user. You can also pass in that user's name which allows you to get notifications and track progress in a human-readable way.

---

## Best practices for loading the Bento snippet

The Bento embeddable is compressed and cached for performance. The main thing you can do to ensure load performance is to load the snippet async so it's not blocking.

---

## Staging vs. Production

We are commonly asked if we support multiple app tokens (prod and staging). You can use the same app token if needed in a Staging environment.

If you do this, we recommend appending the environment to the end of the account name (i.e. AcmeCo (Prod) vs. AcmeCo (Staging))

Other best practices for staging vs. production:

- Pass in the environment attribute (staging / production) to Bento so you can launch guides to each environment as needed
- If you have links in your guides that would change between staging and production you can pass in the base URL as a variable and use dynamic URLs

## Next steps after installing

1. Make sure you have at least 1 guide template created
2. Launch that guide to an account/user in order to see Bento appear in your app.

Refer to the detailed
[documentation](http://docs.trybento.co/)
and reach out with any questions, we always appreciate feedback on the pain points.

# Install Bento in staging vs. production

## Staging vs. Production

We are commonly asked if we support multiple app tokens (prod and staging). You can use the same app token if needed in a Staging environment.

If you do this, we recommend appending the environment to the end of the account name (i.e. AcmeCo (Prod) vs. AcmeCo (Staging))

Other best practices for staging vs. production:

- Pass in the environment attribute (staging / production) to Bento so you can launch guides to each environment as needed
- If you have links in your guides that would change between staging and production you can pass in the base URL as a variable and use dynamic URLs

### FAQ:

What is the best way to add individual users that are not part of any accounts?

- This is less a technical question and more about how you want the experience to be for Bento admins and your users
- If you want your users to all have a similar onboarding experience you could group all these users under one “fake” account and that way any guide edits or Admins make would be made on that account level and launching can be done to that account
- Alternatively, you could use the user name as the account name and each individual user would be considered their own account

# Did you install Bento correctly?

Bento becomes even more magical when it is installed in your environment. We want this installation process to be as seamless as possible.

In addition to our
[documentation](http://docs.trybento.co/)
, we have a diagnostics panel in-app to help you validate the success (or lack thereof) of the installation.

Navigate to the
[integrations tab](https://everboarding.trybento.co/data-and-integrations)
in Bento to see the Bento installation health.

Before getting the snippet installed, you will see this message:

[![](https://downloads.intercomcdn.com/i/o/756922171/56d18a29f7c23133fee314f1/Screen+Shot+2023-06-05+at+1.55.10+PM.png)](https://downloads.intercomcdn.com/i/o/756922171/56d18a29f7c23133fee314f1/Screen+Shot+2023-06-05+at+1.55.10+PM.png)

As you follow the installation instructions, the diagnostic panel will show you where you have successfully installed Bento and where there are gaps.

[![](https://downloads.intercomcdn.com/i/o/756923511/61bbd1a8f98fead0066e25f0/Screen+Shot+2023-06-05+at+1.59.25+PM.png)](https://downloads.intercomcdn.com/i/o/756923511/61bbd1a8f98fead0066e25f0/Screen+Shot+2023-06-05+at+1.59.25+PM.png)

On top of this installation health check, in the background, we are running checks to see how many times you are pinging Bento. If any of the following events happen you will see excessive
_/embed/diagnostics_
calls in the console and you will hear from us.

Events we are monitoring:

- rapid initializations (>=5 initialize calls within 10s of the first)
- excessive initializations (>= 10 initialize calls during the entire page session)
- duplicate initializations (initialize called without changing the bentoSettings object)
- unnecessary reset (calling reset even though there's a valid bentoSettings object)
- bentoSettings validation errors
- calls to deprecated/"private" members of
  `window.Bento`

# FAQ: installation

[Bento docs](http://docs.trybento.co/)

Below are commonly asked questions about Bento installation.

See our notion installation docs for further detail.

**This is a living document so please check back here as needed to see the latest.**

## What does this error mean?

_Content Security Policy configuration_

If you run into an error like this:

```
Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource at https://assets.trybento.co/bento-embed.js. (Reason: CORS header 'Access-Control-Allow-Origin' missing). Status code: 200.
```

This is likely due to a misconfiguration based on your Content Security Policy settings. You will need to allowlist
[trybento.co](http://trybento.co/)
to load images and the Bento snippet.

Bento supports Google strict CSPv3, and we provide guidance on how to work with CSV v1 or v2, all outlined in
[our docs](http://docs.trybento.co/)
.

## How do I add Bento to our staging environment?

Currently Bento doesn't support multiple app tokens, but there are two ways you can achieve the testing functionality that you are looking for:

1. You can launch a guide to a specific fake account (i.e. one of your own accounts) rather than launching to everyone, to test.

   1. You can always delete, adjust, and relaunch to your test accounts as needed so it is ready for your target audience.

2. You are welcome to use the same app token in Staging.

   1. If you do, we recommend appending the environment to the end of the account name (i.e. AcmeCo (Prod) vs. AcmeCo (Staging)).

# Tag users via CSV for targeting

You might find out from Customer Success or even Marketing that a particular subset of users needs a special guide (i.e. a banner message). If that set is > 15, it'd be very cumbersome to individually build that list in a guide's targeting tab.

Instead, you can upload them via CSV and tag them.

[![](https://downloads.intercomcdn.com/i/o/756998933/999e4333dfe53d7c32fe5de5/Screen+Shot+2023-06-05+at+2.59.53+PM.png)](https://downloads.intercomcdn.com/i/o/756998933/999e4333dfe53d7c32fe5de5/Screen+Shot+2023-06-05+at+2.59.53+PM.png)

## How to add tags

1. Navigate to
   [Data](https://everboarding.trybento.co/data-and-integrations?tab=attributes)
   > Attributes > Add attributes (CSV)
2. Select whether you want to tag users, or add an attributes. Select whether this is at the user or account level.
3. Download the CSV template that is generated for you. This template is
   _unique_
   depending on the configurations in step 2!
4. Populate the CSV per the headers in the template and re-upload

## How to use the Tag when targeting

Tags will appear under
**user: Bento tag**
or
**account: Bento tag**
and you can use them just like any other targeting attribute.

[![](https://downloads.intercomcdn.com/i/o/634818670/834883b6b219a51b5e1d69b8/Screen+Shot+2022-12-13+at+9.41.48+PM.png)](https://downloads.intercomcdn.com/i/o/634818670/834883b6b219a51b5e1d69b8/Screen+Shot+2022-12-13+at+9.41.48+PM.png)

# Send attributes and events to Bento

## Passing Data into Bento

Today, there are 2 ways to dynamically add attributes and events into Bento:

- Various
  [integrations](https://everboarding.trybento.co/data-and-integrations)
- Bento
  [snippet](https://docs.trybento.co/docs/getting-started/installation)

In addition, there is a manual way to add attributes for existing users

- [CSV upload](https://help.trybento.co/en/articles/6818267-tag-users-via-csv-for-targeting)

Additional methods (e.g., Zapier) are on the near-term roadmap but no timeline yet.

## Using the attributes data

1. [Launch](https://help.trybento.co/en/articles/5839169-auto-launching-guides)
   guides to select users or accounts

   1. You can use account or user attributes (like role, industry, etc.) to launch different guides to different accounts / users

2. Use
   [dynamic URLs](https://help.trybento.co/en/articles/5979053-dynamic-urls-content)
   to take users to a page or set the location of a guide

   1. Pass in attributes that you will need to fill URL with variables that are unique for each account

## Using the events data

1. Take users to
   [particular parts of your app](https://trybento.notion.site/Triggering-actions-based-on-ButtonClicked-7ad184595198443dba8ad2a6f9ef266c)
   rather than just a URL

   1. For example, if your settings live in a modal in your app, when a user clicks a button in the guide we can trigger the action that opens the modal

2. [Auto-complete](https://help.trybento.co/en/articles/5853146-auto-completing-steps)
   steps based on user actions

   1. Users can manually specify if they completed a step but the experience is much more satisfying if the step is automatically completed when the user does the required action

# Add user or account attributes via CSV

Head to the
[data](https://everboarding.trybento.co/data-and-integrations)
tab in Bento to see what data already is being passed in.

If you don't see an attribute you need you can manually pass in attributes for users and accounts via CSV.

These attributes can be used for launching guides or for dynamic URLs.

You can only add attributes manually (like this) for users and accounts that are already in Bento, not new users.

## How to

Add attributes via CSV from the
[Attributes tab in Bento.](https://everboarding.trybento.co/data-and-integrations?tab=attributes)

[![](https://downloads.intercomcdn.com/i/o/756997106/121306cbbd94f8cd16eb73d5/Screen+Shot+2023-06-05+at+2.59.53+PM.png)](https://downloads.intercomcdn.com/i/o/756997106/121306cbbd94f8cd16eb73d5/Screen+Shot+2023-06-05+at+2.59.53+PM.png)

1. Choose Account or User level attributes
2. Choose one-off attribute (tag) or a permanent attribute

   1. A one-off attribute will load under the attribute 'Bento tag'. The Tag can be replaced by re-uploading different files.
   2. Permanent attributes will have their own label. If you want to create a new attribute for a set of users this is choice you want.

3. Download the template. There has to be a column for unique account_ids or user_ids that match what is already in Bento

## Watch-outs

- New users and accounts cannot be created this way
- Unlike with tags, when an attribute is created, it will appear for every account and/or user in your system. Where you have no values that attribute will still appear in the customer details table. Therefore be mindful about how many attributes you create.

# Webhooks

## Events supported by Webhooks

The Webhooks API allows Bento to notify external services of guide activity using JSON payloads sent with HTTP POST requests.

Using these payloads, you can execute actions accordingly on your own backend systems, or connect other services.

The follow events will trigger a webhook:

- Guide first viewed (guideViewed)
- Step first viewed (stepViewed)
- Guide completed (guideCompleted)
- Step completed (stepCompleted)
- Branching choices (branchingChoices)
- Answers to input questions (inputAnswers)

The name in parenthesis is the value for “eventType” when parsing the request payload.

## **Create an endpoint that can receive Webhooks**

To listen to bento events on your backend service, create an endpoint that can accept POST requests. For example, using node.js and express:

```
router.post(
'/bento-webhook',
async (req: Request, res: Response, _next: NextFunction) => {
const body = req.body;
const parsed = parseJsonSafely(body);

logger.info(
`[bento-webhook] Got a webhook payload ${JSON.stringify(parsed, null, 2)}`
);

return res.status(200).end();
}
);
```

The endpoint should quickly return a 2xx status code, or Bento will consider the request as failing.

Failed requests will retry 10 times with an exponential backoff, but once it fails permanently, the integration will be disabled.

For added security, also configure a secret key that can be checked in this endpoint. This will help the backend service verify who the sender is, and as such, is
**highly recommended**
. The secret key will be included in the request header as '
`Secret-Key`
'.

To enable webhook integrations, click “Connect” in the webhook integration block on the
[integration page](https://everboarding.trybento.co/data-and-integrations)
and configure the destination address (from the prior step).

- Ensure the integration is toggled on

[![](https://downloads.intercomcdn.com/i/o/853501307/15240bc844f8fe7c8f2fa4e8/Screen+Shot+2023-10-14+at+4.12.01+PM.png)](https://downloads.intercomcdn.com/i/o/853501307/15240bc844f8fe7c8f2fa4e8/Screen+Shot+2023-10-14+at+4.12.01+PM.png)

## Testing & payload

Once the information is entered, you can click “Send test event” and Bento will ping the endpoint with a small test payload.
**Click save to confirm the integration.**

✨ Your endpoint should begin to receive payloads when events trigger.

**Example payload from a webhook event:**

```
{
eventType: 'stepCompleted',
accountId: 'test',
accountName: 'test',
userId: '634f1cbb867f15000e02d4db',
userEmail: 'test@test.com',
data: {
    stepEntityId: 'adc2f9f1-9374-4b27-b225-d227631c30ae',
    stepName: 'Test',
    guideEntityId: '0178ded3-2a88-4f2d-b3f8-2129f0286a8b',
    guideName: 'Set up'
},
timestamp: '2022-10-18T21:59:26.503Z',
eventId: '2612b526-f431-4e12-99a7-78fff883af58'
}
```

**Note**
: By default, we don't send webhooks for internal accounts (e.g., users using your companies domain in their email). For testing, use a personal email or reach out and we can change that setting for you.

# Styles: set your global style settings

## What you get out of the box

Bento is a component added to your page and will automatically inherit styling from your app including:

- Font type
- Font sizes
- Font weights
- Spacing

**Note**
: Bento inherits the root setting from your app

## Styling

[General styles includes:](https://everboarding.trybento.co/styles?anchor=colors)

- Colors
- Font sizes
- Visual tags
- Sidebar (style, header, toggle)
- Advanced (mobile, custom CSS) <- growth plan only

These apply consistently across all guide types.

[Guide specific styles](https://everboarding.trybento.co/styles?tab=guide-specific)
apply to the various guide types. Broken down by:

- Checklists
- Tooltips
- Empty states (cards)
- Announcements (modals and banners)

As you change styles, you will see the change reflected in the preview. Be sure to toggle between the different preview screens to see how the changes impact different guides and different implementations (inline vs. sidebar)

## Advanced styling

Reach out if you want access to the Custom CSS feature which allows you to override any element of the page, from changing the styling of each button to even changing the position or look and feel of the progress bar. CSS is only available on the growth plan.

If you want to override your inherited font, you can do that with CSS. As long as the font is defined in your app, on the page, you can pass the font name to Bento via CSS and we will showcase it.

```
  font-family: 'font-name';
```

[![](https://downloads.intercomcdn.com/i/o/813186862/c997cc0fb1ff5b9ece5ed724/Screen+Shot+2023-08-22+at+2.06.46+PM.png)](https://downloads.intercomcdn.com/i/o/813186862/c997cc0fb1ff5b9ece5ed724/Screen+Shot+2023-08-22+at+2.06.46+PM.png)

## **Frequently asked questions**

How do I hide Bento on certain pages? Read more
[here](https://help.trybento.co/en/articles/6866197-styles-sidebar)

- Location of the guides are controlled on the guide level
- The sidebar toggle is the only experience that shows up across your entire app, wherever the snippet is installed.
- You can hide the Bento toggle on certain pages under Toggle Visibility

[![](https://downloads.intercomcdn.com/i/o/813189751/ae1cb51c4c4be3aa062ce844/Screen+Shot+2023-08-22+at+2.10.48+PM.png)](https://downloads.intercomcdn.com/i/o/813189751/ae1cb51c4c4be3aa062ce844/Screen+Shot+2023-08-22+at+2.10.48+PM.png)

Can I customize my buttons?

- Currently you can use custom CSS. Out of the box functionality is coming soon.

Can I change the text or icon of the visual tag

- Absolutely! Read more
  [here](https://app.intercom.com/a/apps/l5idtyef/articles/articles/5839174/show)

# Where do you want your onboarding checklist?

With Bento, you can embed the onboarding checklist anywhere in your product. Often customers put it on an existing dashboard page (above empty boxes) or on a separate page completely.

## Option 1: Place the onboarding checklist on a new page

### Create a new page in app

First,
**create a new page**
in your application for Bento to live <--
_engineering required_

Here is an example of Correlated's onboarding guide created by Bento on a separate page in their app with a sidebar navigation element.

[![](https://downloads.intercomcdn.com/i/o/681579310/414a5259d43c9b92093be93c/Screen+Shot+2023-02-28+at+5.05.57+PM.png)](https://downloads.intercomcdn.com/i/o/681579310/414a5259d43c9b92093be93c/Screen+Shot+2023-02-28+at+5.05.57+PM.png)

#### Control in-app pages / elements

Since we never want your users to see an empty page, listen to Bento events to appropriately handle the various elements. <--
_engineering required_

We want to conditionally show the onboarding page and navigation element onGuideLoad.

See more information on Bento events and code samples
[here](https://trybento.notion.site/Re-directing-or-hiding-Bento-based-on-guide-completion-c6516f8013414894afd5ba0e9e0a7d19)

[![](https://downloads.intercomcdn.com/i/o/681584372/2145b8209399f2564599e8c4/Screen+Shot+2023-02-28+at+5.20.29+PM.png)](https://downloads.intercomcdn.com/i/o/681584372/2145b8209399f2564599e8c4/Screen+Shot+2023-02-28+at+5.20.29+PM.png)

#### See below how to embed the onboarding checklist and what the completed behaviour looks like...

## Option 2: Place the onboarding checklist anywhere in your app

In this case, you don't need to create a new page you can just choose where in your app you want to place Bento.

## Embed onboarding checklist

Using our no-code editor you can place the onboarding checklist on your newly created page.

[Embed checklist](https://everboarding.trybento.co/settings/inline-embed)

## Completed checklist behaviour

When the checklist is active they will see the onboarding checklist. You can control what will see when the checklist is completed via Bento customization <--
_no engineering required_

Head to
[Bento styles --> All guides](https://everboarding.trybento.co/styles?anchor=allGuidesPage)
page and decide what you want to see when there are no more active guides.

[![](https://downloads.intercomcdn.com/i/o/681587019/695458e26084f37217d2c7bf/Screen+Shot+2023-02-28+at+5.28.00+PM.png)](https://downloads.intercomcdn.com/i/o/681587019/695458e26084f37217d2c7bf/Screen+Shot+2023-02-28+at+5.28.00+PM.png)
