> [!NOTE]
> This project involves creating OAS documentation as part of the [Learn Swagger and the Open API Specification](https://www.udemy.com/course/learn-swagger-and-the-open-api-specification/) course. Even though the task was for OAS 2.0, I completed it using the latest OAS 3.0 version.

# :link: Link to the project on Swagger

[https://app.swaggerhub.com/apis/IlonaTymchuk/StripeUsageRecords/2023-10-16](https://app.swaggerhub.com/apis/IlonaTymchuk/StripeUsageRecords/2023-10-16)

# :paperclip: Description of the task

Stripe is a company that has an API for credit card transactions. Online companies often use it as a way to charge their customers. Customers will enter credit card information at a company’s website, and then the company’s servers will make calls to the Stripe API to make those transactions happen. This way, the companies do not need to set up relationships with credit card companies. Stripe is used by a very large number of companies and handles billions of dollars every year.

There’s no reason to think that Stripe uses OAS, but in this exercise, imagine that they do. It would take weeks to create an OAS file for the entire Swagger API, so we are going to just use one piece of it, which is the Usage Records section resource. The Usage Records API requests are used to send customer usage and metrics to Stripe. I chose this because it’s smaller than most of the resources, but it will still allow you to make a real-world example.

The documentation for this endpoint is at:
[https://stripe.com/docs/api/usage_records?lang=curl](https://stripe.com/docs/api/usage_records?lang=curl)

## General information

Open up the Swagger editor and from the File menu, clear the editor.

1. Start with the Swagger version of 2.0.
2. Now add the info section. You will need to find the version. Open [https://stripe.com/docs/api/versioning?lang=curl](https://stripe.com/docs/api/versioning?lang=curl) and notice the current version. As of the writing of this exercise, that version is 2019-02-19.
3. For the title, say “Stripe Usage Records”.
4. For the description, take the description from [https://stripe.com/docs/api/usage_records?lang=curl](https://stripe.com/docs/api/usage_records?lang=curl). Note that metered billing is a link to [https://stripe.com/docs/billing/subscriptions/metered-billing](https://stripe.com/docs/billing/subscriptions/metered-billing). Use this Markdown to indicate the link, placing it where the text says “metered billing”:

``[metered billing](https://stripe.com/docs/billing/subscriptions/metered-billing)``


