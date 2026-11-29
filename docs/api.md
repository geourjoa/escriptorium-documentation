---
title: eScriptorium's API
summary: About the API of eScriptorium.
authors:
    - Alix Chagué
date: 2023-04-21
---

# eScriptorium's API

!!! Note
    An API (for Application Programming Interface) is an interface that allows a program to interact with the application without using human actions on the graphic interface.

eScriptorium has an RESTful API endpoint accessible at `{base_url}/api/`.  

> For example : `escriptorium.example/api`.

## Documentation of the endpoints

The list of endpoints is documented by the application itself, in your instance:

- `{base_url}/api/swagger/`: interactive documentation (Swagger UI), where you can read about each endpoint;
- `{base_url}/api/redoc/`: the same documentation, presented with ReDoc;
- `{base_url}/api/schema/`: the OpenAPI schema, which can be used by other tools.

## Authentication

Requests to the API must be authenticated. Besides the usual login session, you can use an API token:

- Your token is displayed in your profile, in the "API key" tab (`{base_url}/profile/apikey/`). A button allows you to regenerate it, which invalidates the previous one.
- Send it in the `Authorization` header of your requests, for example: `curl {base_url}/api/documents/ -H 'Authorization: Token <your token>'`.
- You can also obtain it by sending a `POST` request with your `username` and `password` to `{base_url}/api/token-auth/`. The response contains the token. Adding `regenerate` to the request data generates a new token.

## Python library

You can use the escriptorium-connector Python library to interact with the application's API. You can find more information about it here: [https://pypi.org/project/escriptorium-connector/](https://pypi.org/project/escriptorium-connector/)
