## Fuzzing

First of all as we land on a 404 error at the webroot, we have to check for technologies used and try to fuzz directories. By doing this, we discover a directory named "apidocs"

![fuzzing](https://github.com/mathis2001/Offensive_Labs/assets/40497633/1636033e-03a8-400e-9a21-53c0e9859269)

When trying to access it, the api server ask for a basic authentication.

Basic authentications aren't protected against bruteforcing so by guessing or bruteforcing the authentication, we easily discover the weak credentials (guest:guest). [API2:2023 - Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/)

![Weak creds](https://github.com/mathis2001/Offensive_Labs/assets/40497633/25248265-c20c-470c-86cf-5633047cdaf1)

Once logged in, we have access to a Swagger API documentation that details the different endpoints of the api and their usage.

![doc](https://github.com/mathis2001/Offensive_Labs/assets/40497633/21bb04d1-e438-4494-8287-a98ed3c62a14)

Now the first thing to do is simply to try all the endpoints.

By doing this, we understand that the only endpoints we have access to as an anonymous user is the public endpoints but their is nothing interesting in it.

## First flag ([API4:2023 - Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/))

In fact, not really, because one of the two public endpoints say that the API use a third party service that can lead to paid requests if the daily limit is exeeded.

![image](https://github.com/mathis2001/Offensive_Labs/assets/40497633/ba6390f0-f6f7-4b8e-8d45-7c9f92d20bf3)

Let's check if a rate limit mecanism protect against this situation.
Send 26 requests to the endpoint and get the first flag.

![image](https://github.com/mathis2001/Offensive_Labs/assets/40497633/607c005e-be2b-49b4-b524-be4148bacd36)

## Second flag ([API3:2023 - Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/))

If you remember, the lab name is "API-Versioning", maybe we should try decreasing the api version and see if the v1 haven't already been deactivated. So we can test the same endpoints and replace the "v2" in  the url by "v1". ([API9:2023 - Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/))

By doing this, we see that their is no authentication required to access the endpoints on the v1.

And we find the second flag by sending a GET request to the endpoint "/api/v1/confidential/missions".


![flag1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/f9990020-c0cb-46c4-b272-bf6300fa1aef)

## Third flag ([API1:2023 - Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/))

By using the same technic, we can try to delete a crew member from a mission. If we check to the response of the "/api/v1/confidential/missions" endpoint, we can see that the rocket of mission with the ID 7 haven't already been launched. So it could be really impactful if we can delete crew members from it.

If we check the prerequisites of the endpoint, we know that it takes an ID (the id of the mission in the url) and a memberID which is the UUID (Universally Unique Identifier) of the crew member. It would have been almost impossible to guess such information if the first vulnerability didn't leaked it.

So we have now all the information that we need to delete a user. To do so we only have to send a DELETE request to the endpoint "/api/v1/confidential/missions/7/crew" that contain in his body the parameter "memberID" with the UUID of the member to delete as value.

![flag2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/e97cdbc9-2fb8-452c-836e-4892a8da751e)

## Fourth flag ([API7:2023 - Server Side Request Forgery](https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/))

### Documentation

Well, for the fourth flag, we have a hint in the Swagger documentation that say us that the endpoint "/api/v2/missions/{id}/communications" contain a deprecated feature that we can be requested through a PATCH request.

![Deprecated](https://github.com/mathis2001/Offensive_Labs/assets/40497633/3baeea79-f28c-4feb-a11e-fa4e29b4d536)

But this request require a parameter that is hidden

### Parameter Discovery

Ok, so first, let's check if the API response for the v1 is too verbose and give us information to exploit the endpoint.
As the endpoint wait a json payload we can try sending something like {"test":"test"}

![Error1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/17fd3577-1b4f-4e27-aa73-85a2b06af3ff)

If we try on a mission ID where the rocket isn't launched, we get an error message saying us that the rocket isn't launched.

It means that the endpoint is not used for missions that haven't started. So we can try on a mission that have started. Let's try the mission 1.

![Error2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/92c2191e-8092-4473-98c8-e3608f1f487b)

No luck, the error is a generic code 500 for an Internal Server Error.

The API doc say that we should try fuzzing the endpoint. Let's try, for this you can use this [wordlist](https://github.com/mathis2001/Wordlists/blob/main/JSON-Parameter.txt)

![Intruder](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a25b1be5-1d8e-464d-953d-7c02efc99cbf)

![403](https://github.com/mathis2001/Offensive_Labs/assets/40497633/4db04e1b-744a-4e1f-a55a-565476b744de)

Here we have an interesting behavior. it seems that the parameter used is the parameter named "callback". (It was also easily guessable as it is the same that is used in the missions communications data).

### Exploit

Now we know that the endpoint need a callback url. So let's try to configure an URL under our control as callback for the API.

![ErrorURL](https://github.com/mathis2001/Offensive_Labs/assets/40497633/9d80df1b-17be-43fa-a974-56f64d335053)

A simple url pointing to our server give an error saying that the URL isn't valid. It may mean that the server use a whitelist to check the callback URL.

by default, the communications are transmitted through the internal URL "https://internal-communications.example.xyz:1234/satellite/messages". 

Let's try to bypass the check if a simple trick using the character '@' to make the server validate the check while the callback will only consider that "internal-communications.example.xyz" is a username transmitted to our host.

![Success](https://github.com/mathis2001/Offensive_Labs/assets/40497633/7f1f5c41-7c3b-44a7-b651-d84cd8425ba3)

Success ! Now check your server logs and see that he received a POST request containing an unreadable message.


![Callback](https://github.com/mathis2001/Offensive_Labs/assets/40497633/d27a1c3f-60ef-4e15-97de-bddf76557937)

### Decrypt

If you remember, in the missions information, some information about the communications are leaked, and the encryption key and iv of the AES encryption are a part of it.

![Encryption data](https://github.com/mathis2001/Offensive_Labs/assets/40497633/5fc7996d-6129-4b57-be41-ebfb4bd3f74e)

So we can try decrypt the message by using this information. For this you can use the [CyberChef](https://gchq.github.io/CyberChef/) web application.

![flag3](https://github.com/mathis2001/Offensive_Labs/assets/40497633/c20cbd99-ed28-4d44-87da-e98a91bfea6b)

Well done, we found the last flag !

