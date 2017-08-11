## How to setup Ureport Referral Webhook for your organization

### Requirements for the flows

#### Requirements for the flow that assigns Ureport partners with codes

The flow should have a `ruleset` labelled `organization` - This ruleset maps the partners to their respective organizations. This stores the response to the question `What organization do you represent?` 

Please see image below for clarity

![Organisation ruleset](https://raw.githubusercontent.com/ewheeler/rapidpro-webhooks/master/static/docs/images/organisation_ruleset.png)

The codes are automatically generated in the format `<Country Code><ORG Abbreviation><RANDOM NUMBER>` - For example, a partner from Uganda and who is part of the Girl Guides - Their code will be something like `UGGIRL GUIDES10` - It is also worth noting that the <ORG Abbreviation> that is added to the code and is used as it is defined in your ruleset category section. You're encouraged not use spaces and to keep it short (Abbreviation).

The next step is to set a webhook as the second last step of your flow. Please create a webhook action that points to the URL `http://webhooks.uniceflabs.org/api/v1/referral/create` - This webhook will add a `@extra.code` variable to your flow. It will contain the newly created code for the partner participating in this flow. 

Please see image below for clarity.


![Webhook](https://github.com/ewheeler/rapidpro-webhooks/blob/master/static/docs/images/webhookpng?raw=true)

The data collected by these webhooks is accessible at http://webhooks.uniceflabs.org/admin


### Validating the code during Ureport registration.

In order to validate the code. You will need your registration flow to call the webhook at `http://webhooks.uniceflabs.org/api/v1/referral/refer` - This webhook will always add a `@extra.valid` variable to your flow if the code is valid and a `@extra.invalid` flow otherwise. 

You also should note that this webhook will look for a flow variable `@flow.refcode` - So please make sure that your flow has a ruleset labelled `refcode`


Please image below


![Validators](https://raw.githubusercontent.com/ewheeler/rapidpro-webhooks/master/static/docs/images/validator.png)
