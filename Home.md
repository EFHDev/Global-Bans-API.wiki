# Global Bans API Documentation

Welcome to the Global Bans API Documentation! This documentation provides detailed information on how to integrate and use the Global Bans API to access global ban-related data.

![GlobalBans logo](https://cdn.discordapp.com/attachments/1116718992808226837/1124004050870997022/Untitled-1-Recovered.png)

## Table of Contents

1. [Introduction](#introduction)
2. [Authentication](#authentication)
3. [Endpoints](#endpoints)
4. [Rate Limiting](#rate-limiting)
5. [Error Handling](#error-handling)
6. [Examples](#examples)
7. [Conclusion](#conclusion)

## Introduction

The Global Bans API allows you to retrieve information about global bans from various sources. It provides access to ban data, including ban status, duration, reason, and other relevant information. This API is designed to help developers integrate global ban functionality into their applications and services.

## Authentication

To access the Global Bans API, you need to include an API token in the `Authorization` header of your requests. The API token should be obtained from the Global Bans platform. Please refer to the authentication section in the API documentation for details on how to authenticate and obtain an API token.
## Security

Global Bans retains logs of every request, and what API key it was made with. Misuse WILL lead to termination. This includes but isnt limited to unfair usage, unfair banning, Scraping the database, and more. Please check our [API's terms of use. ](https://github.com/EFHDev/Global-Bans-API/wiki/API-Terms-of-Use.)

## Endpoints

The Global Bans API provides the following endpoints:
GlobalBans only uses ``POST`` and ``GET`` methods, as of 6/29/2023. 

``* = Require Auth*``

1. `GET /api/user/check`?user` - Check the current status of a player. 
2. `GET /api/user/history/`?player``?type` - Retrieve detailed information about a specific global ban. \*

For more details on each endpoint, including request and response formats, please refer to the API documentation.

## Rate Limiting

To ensure fair usage and protect the stability of the API, rate limiting is applied. The rate limits are as follows:

- Requests per minute (RPM): 60
- Requests per hour (RPH): 3600

If you exceed the rate limits, you will receive a `429 Too Many Requests` response. Please make sure to handle rate limit responses and adjust your API usage accordingly.

In the event you need more RPM. Please contact us.

## Error Handling

The Global Bans API follows standard HTTP status codes to indicate the success or failure of a request. In case of an error, the API will respond with an appropriate HTTP status code and a JSON response body containing an error message.

For detailed information on error responses and their meanings, please refer to the individual pages for the endpoint you seek.

## Examples

Here are a few examples to get you started with using the Global Bans API:

- [Retrieve a player's file.](https://github.com/EFHDev/Global-Bans-API/wiki/api-user-history)
- [Get a players current global ban status](https://github.com/EFHDev/Global-Bans-API/wiki/api-user-check)
- [Create a new global ban](https://github.com/EFHDev/Global-Bans-API/wiki/API-user-addBan)  --Only Available to those with explicit access.
- [Add a note to a user](https://github.com/EFHDev/Global-Bans-API/wiki/api-user-addNote)

Please refer to the examples for sample code, and info on these endpoints, with examples in both JS and Java (Java ones could be rough)

## Conclusion

The Global Bans API provides a powerful way to access and manage global ban data. With the information and resources provided in this documentation, you should now be equipped to integrate the API into your applications and services.

If you have any further questions or need assistance, please reach out to our support team. Happy integrating!