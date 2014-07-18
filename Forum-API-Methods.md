All requests are to be made to the following base URL, followed by an endpoint and appropriate parameters:

    http://forums.hummingbird.me

## Requirements

If you are planning to use/support any user functionality (private messages, posting comments) it is recommended that you read this first.

You should always pass the `auth_token` and the `_forum_session` cookies in your request header if the user is logged in. This ensures that you get the correct information about that user (E.g last read post number). The same goes for the CSRF Token.

### CSRF Token

#### What is [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery)?

> Cross-site request forgery, also known as a one-click attack or session riding and abbreviated as CSRF (sometimes pronounced sea-surf) or XSRF, is a type of malicious exploit of a website whereby unauthorized commands are transmitted from a user that the website trusts. Unlike cross-site scripting (XSS), which exploits the trust a user has for a particular site, CSRF exploits the trust that a site has in a user's browser.

The forums use CSRF to validate all `POST` requests.

#### How do i get the CSRF Token?

CSRF Tokens can be retrieved from the html response of the forum home page.

Url: `http://forums.hummingbird.me`

`<meta content="authenticity_token" name="csrf-param" />`  
`<meta content="{token_value}" name="csrf-token" />`

It is recommended to store this value and also check for it frequently as it will be needed for `POST` requests.

#### How do i include the token as part of the POST request?

Simply add a `X-CSRF-TOKEN` header field in your request which has the value of token.
Also don't forget to add a `X-Requested-With` header field with the value of `XMLHttpRequest` or you won't be able to successfully `POST`.

### Forum session

A forum session cookie also needs to be passed in order to successfully `POST` methods and also to `GET` some methods.

#### How do i get the forum session cookie?

The forum cookie can only be obtained if there is an `auth_token` cookie set in your request.  
To do that simply add `auth_token` with the users' token to the `Cookie` header of your request.

The resulting header will look something similar to:

`Cookie: auth_token={auth_token};`

The forum cookie can be obtained by checking the `Set-Cookie` header of the response for the key `_forum_session`.

It is recommended to store the value of `_forum_session` as you will need it for `POST` and `GET` methods.
It is also recommended to check for `_forum_session` in the `Set-Cookie` header and update it accordingly every request as it will change after a certain amount of time.

#### How do i include the forum session cookie?

The same way you included the `auth_token` into your request, but with a `_forum_session` key instead.

The resulting header will look something similar to:

`Cookie: auth_token={auth_token}; _forum_session={forum_session}`

### Overview

#### Category

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/categories.json` | [Get category overview](#category--get-category-overview)

#### Topic

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/latest.json?page={page}` | [Get latest topics](#topic--get-latest-topics)
`GET` | `/category/{category_slug}.json?page={page}` | [Get topics](#topic--get-topics)

#### Comment

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/t/{topic_id}/{post_position}.json` | [Get comments](#comment--get-comments)

## Category – Get category overview

    GET /categories.json

#### Response

    To be added

## Topic – Get latest topics

    GET /category/{category_slug}.json?page={page}

#### Parameters

- **`category_slug`** *(required)*  
The slug of the category
- **`page`** *(required)*  
The page number to fetch.

#### Response

    To be added

## Topic – Get topics

    GET /latest.json?page={page}

#### Parameters

- **`page`** *(required)*  
The page number to fetch.

#### Response

    To be added

## Comment – Get comments

    GET /t/{topic_id}/{post_position}.json

#### Parameters

- **`topic_id`** *(required)*  
The id of the topic
- **`post_position`** *(required)*  
The post position to load (set 0 to load the first comments)

#### Response

    To be added

