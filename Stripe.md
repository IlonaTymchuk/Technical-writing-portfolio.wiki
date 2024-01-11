> [!NOTE]
> This project involves creating OAS documentation as part of the [Learn Swagger and the Open API Specification](https://www.udemy.com/course/learn-swagger-and-the-open-api-specification/) course. Even though the task was for OAS 2.0, I completed it using the latest OAS 3.0 version.

# Link to the project on Swagger

[https://app.swaggerhub.com/apis/IlonaTymchuk/StripeUsageRecords/2023-10-16](https://app.swaggerhub.com/apis/IlonaTymchuk/StripeUsageRecords/2023-10-16)

# Description of the task

Stripe is a company that has an API for credit card transactions. Online companies often use it as a way to charge their customers. Customers will enter credit card information at a company’s website, and then the company’s servers will make calls to the Stripe API to make those transactions happen. This way, the companies do not need to set up relationships with credit card companies. Stripe is used by a very large number of companies and handles billions of dollars every year.

There’s no reason to think that Stripe uses OAS, but in this exercise, imagine that they do. It would take weeks to create an OAS file for the entire Swagger API, so we are going to just use one piece of it, which is the Usage Records section resource. The Usage Records API requests are used to send customer usage and metrics to Stripe. I chose this because it’s smaller than most of the resources, but it will still allow you to make a real-world example.

The documentation for this endpoint is at:
[https://stripe.com/docs/api/usage_records?lang=curl](https://stripe.com/docs/api/usage_records?lang=curl)

## General information

Open up the Swagger editor and from the File menu, clear the editor.

1. Start with the Swagger version of 2.0.
2. Now add the info section. You will need to find the version. Open [https://stripe.com/docs/api/versioning?lang=curl](https://stripe.com/docs/api/versioning?lang=curl) and notice the current version. As of the writing of this exercise, that version is 2019-02-19.
3. For the title, say “Stripe Usage Records”.
4. For the description, take the description from [https://stripe.com/docs/api/usage_records?lang=curl](https://stripe.com/docs/api/usage_records?lang=curl). Note that metered billing is a link to [https://stripe.com/docs/billing/subscriptions/metered-billing](https://stripe.com/docs/billing/subscriptions/metered-billing).
5. Now you are done with the info section. Next, add the host, basePath, and scheme. To figure that out, look at one of the Usage Records endpoints:
https://stripe.com/docs/api/usage_records/create?lang=curl. To the right, under the Curl tab, you will see an example request. After the word “curl”, you can see the URL, which contains the host, basePath, and scheme. As of the writing of this exercise, the host is [api.stripe.com](http://api.stripe.com/), the basePath is /v1, and the schemes are just one item: https
6. Finally, add consumes and produces. If you look at the introduction [https://stripe.com/docs/api?lang=curl](https://stripe.com/docs/api?lang=curl), you will see that the API accepts form-encoded data and returns JSON. This means that consumes should have one item of **application/x-wwwform-urlencoded** and produces should have one item of **application/json**.

## Security

If you read the Authentication section ([https://stripe.com/docs/api/authentication?lang=curl](https://stripe.com/docs/api/authentication?lang=curl)), you will find that authentication is performed using BasicAuth.

## The Usage Record object

The first part of the Usage Record section of the documentation is the usage record object [https://stripe.com/docs/api/usage_records/object?lang=curl](https://stripe.com/docs/api/usage_records/object?lang=curl)

To add it to your OAS file:

1. Add a definitions section above the **securityDefinitions** key.
2. Within that, add an object called **usageRecord**.
3. Within that, add a properties key, indented.
4. Look at the documentation at the link above, and you will see there are 6 properties to add: **id**, **object**, **livemode**, **quantity**, **subscription_item**, and **timestamp**. Add an id property of type **string**, and for the description, copy the text from the documentation. (“Unique identifier for the object.”)
5. Add an object property. For **type**, use **string**. Again, take the description text from the documentation. Note that object always has a value of “**usage record**”. There are two ways you can handle this. You can simply add the following sentence at the end of the description: value is "**usage_record**". Or you can add an “**enumeration**”, which lists the valid values it can have. In this case, there is only one valid value, which is “**usage record**”.
6. Add a livemode property of type **boolean**. Take the description text from the documentation. To make the “**true**” and “**false**” be monospace font, put them in backticks.
7. Add a quantity property of type **integer**. Take the description text from the documentation.
8. Lastly, add **subscription_item** and **timestamp**, following the same pattern as above. Note that a type of timestamp is not considered valid in OAS 2.0, so you will need to use **integer** instead. For Stripe, timestamp is an integer that encodes a date and time.

## Create a usage record



