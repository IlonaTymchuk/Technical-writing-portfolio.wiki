> [!NOTE]
> This project involves creating OAS documentation as part of the [Learn Swagger and the Open API Specification](https://www.udemy.com/course/learn-swagger-and-the-open-api-specification/) course. Even though the task was for OAS 2.0, I completed it using the latest OAS 3.0 version.

# Link to the project on Swagger

[https://app.swaggerhub.com/apis/Tymchuk/MemeMeister/0.1.0#/](https://app.swaggerhub.com/apis/Tymchuk/MemeMeister/0.1.0#/)

# Description of the task

Imagine you are working for a company called MemeMeister. They have an API where you give it an image and some text, and it superimposes the image on the text and returns a new image. This is very useful in creating memes.

![](https://github.com/IlonaTymchuk/Technical-writing-portfolio/blob/main/meme%20pic.png?raw=true)

There are four APIs: create a meme, get a list of memes and captions, get a meme by ID, and delete a meme. For security, you are using Facebook’s OAuth URL, so that you can log in with your Facebook credentials.

Include description keys wherever possible so that the documentation is complete.

## General Information

The version is 0.1.0. For the title, use “Meme Meister”. For description, say “API to create memes.” In general, the API consumes and produces JSON. 
The API only has responses if successful (200). Those are the only responses you need to document.

## Security

Security is using OAuth, so you will need to create a security definition. You may want to review how to do OAuth security.

Call the security definition oauthFacebook. 

For the authorizationUrl, put https://dev.facebook.com/oauth/authenticate (not a real Facebook URL!). 

The flow is implicit (meaning that users go to a separate site for authentication). There are two scopes – one for reading memes and one for writing memes:

```yaml
scopes:
 write:memes: Modify memes in your account
 read:memes: Read memes in your account
```
Be sure to write a description that mentions Facebook.

## Creating a new meme

### Request

Sample request:

```json
POST
https://dev.mememeister.com/v1/meme?topcaption=excellent&bottomcaption=epic%20fail
```
The caption query parameters are both required. In your description for these query parameters, be sure to mention that the string need to be URL-encoded.

The POST body is of type file and is an image. The MIME type it consumes are:

- image/jpeg
- image/gif
- image/png
- multipart/form-data

**Note:** For type of **file**, the **multipart/form-data** is required.

The security section should use your security definition and have both scopes (write and read).

### Responce

The response produces MIME type image/jpeg, which means the schema is of type file.

## Listing all memes

This GET request will return a list of meme IDs and captions. No images are returned. If you want to get an image, then you use the ID to make a call to the other GET request.

### Request:

```json
GET https://dev.mememeister.com/v1/meme?q=grass
```

The q parameter is a search term and is optional. If used, it will filter the responses based on the search. Mention in the description that it’s URL-encoded.

Security is OAuth with the read scope only.

### Response:

The 200 code response returns JSON like this:

```json
[
 {
 "id": 115,
 "topCaption": "THIS GRASS",
 "bottomCaption": "I'D LIKE TO BURY YOU UNDER IT"
 },
 {
 "id": 543,
 "topCaption": "THE GRASS IS NEVER GREENER",
 "bottomCaption": "ON MARS"
 }
]
```
Create a definitions section with a schema for this.

## Getting a meme

This GET request will return a JPEG given a meme ID.

### Request:

```json
GET https://dev.mememeister.com/v1/meme/543
```

In this example, 543 is the meme ID, which is a required path parameter. 

Security is OAuth with the read scope only. 

The response is identical to the POST response: it returns a JPEG file.

## Deleting a meme

This DELETE request will delete a meme with the specified ID.

### Request:

```json
DELETE https://dev.mememeister.com/v1/meme/543
```

In this example, 543 is the meme ID, which is a required path parameter. 

If successful, returns a 204 response, meaning no content.