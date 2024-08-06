## Fuzzing

First of all as we land on a 404 error at the webroot, we have to check for technologies used and try to fuzz directories. By doing this, we discover a directory named "apidocs", <a href="https://google.com">test</a>

![fuzzing](https://github.com/mathis2001/Offensive_Labs/assets/40497633/1636033e-03a8-400e-9a21-53c0e9859269)

By using the Seclist's API scpecific wordlists, we can also discover an api endpoint "/api/token" that we will talk about later.

![Fuzzing2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/ae3b9e44-3985-4ece-b505-4158403d1cbe)

When trying to access the api documentation, the server ask for a basic authentication.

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

Let's try to bypass the check with a simple trick using the character '@' to make the server validate the check while the callback will only consider that "internal-communications.example.xyz" is a username transmitted to our host.

![Success](https://github.com/mathis2001/Offensive_Labs/assets/40497633/7f1f5c41-7c3b-44a7-b651-d84cd8425ba3)

Success ! Now check your server logs and see that he received a POST request containing an unreadable message.


![Callback](https://github.com/mathis2001/Offensive_Labs/assets/40497633/d27a1c3f-60ef-4e15-97de-bddf76557937)

### Decrypt

If you remember, in the missions information, some information about the communications are leaked, and the encryption key and iv of the AES encryption are a part of it.

![Encryption data](https://github.com/mathis2001/Offensive_Labs/assets/40497633/5fc7996d-6129-4b57-be41-ebfb4bd3f74e)

So we can try decrypt the message by using this information. For this you can use the [CyberChef](https://gchq.github.io/CyberChef/) web application.

![flag3](https://github.com/mathis2001/Offensive_Labs/assets/40497633/c20cbd99-ed28-4d44-87da-e98a91bfea6b)

Well done, we found a new flag !

## Fifth flag ([API2:2023 - Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/))

For this flag, remember that we found an interesting api endpoint (/api/token) while fuzzing. 
This endpoint isn't documented in the API documentation so let's analyze it.

First, it seems to accept only POST requests.

![Method](https://github.com/mathis2001/Offensive_Labs/assets/40497633/09568cd2-b093-42be-af1c-c31b47fccb06)

So let's check what happen if we enter a random json payload

![Check](https://github.com/mathis2001/Offensive_Labs/assets/40497633/0b489dd7-0c21-4144-8a95-c6fa77d43152)

Ok so, now we now that the endpoint expect an email, if we look closely the endpoint name, we can understand that the endpoint must be used for user tokens.
And we have luck because the API documentation give us a potential user email in the "Users" section.

![userdoc](https://github.com/mathis2001/Offensive_Labs/assets/40497633/31b0b6c9-93ef-44c3-a250-72c03d918bfc)

Let's try to do something with it.

![jwt](https://github.com/mathis2001/Offensive_Labs/assets/40497633/1f43f9cf-5b48-4988-b569-dcba6875d170)

Nice, apparently, the endpoint doesn't check for any password and give us the jwt associated with the user email.

Now let's check if we can get the user information via the /api/v2/users/me endpoint.

![flag](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a48e076d-d5d1-494d-922f-7a4d4238fde0)

Flag found !

## Sixth flag ([API8:2023 - Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/))

Being able to account takeover is cool, but we only have one account and it have a very limited "user" role.
It could be interesting to escalate privileges, for this we can try to exploit the JWT.

The server seems to have some checks as we cannot change the jwt content.

![try1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/97a244b9-8781-401f-9c0a-9fc50f901704)

"None" algorithm doesn't work.

![try2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/3652abaa-a131-4f1e-b370-965bea11b650)

Embedded JWK, HMAC key confusion and other bypass methods as well...

But now that we know that the API already contain some weak and default credentials, maybe we can find the JWT secret.

Let's try to crack the JWT with hashcat and a specific wordlist from Seclists.

![JWT_Secret](https://github.com/mathis2001/Offensive_Labs/assets/40497633/e46061fb-8065-47da-8b40-d630e7391052)

Got a hit!

Now that we have the secret, we can forge a valid JWT with the role "admin".

![JWT_forgery](https://github.com/mathis2001/Offensive_Labs/assets/40497633/de7588a4-dbc2-421d-8628-135255ff7a2d)

And check if the privesc worked with the /api/v2/users/me endpoint.

![flag](https://github.com/mathis2001/Offensive_Labs/assets/40497633/17178b36-9adc-460a-9cc8-7795832a8d60)

Well done :)

## Seventh flag ([Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload))

The API documentation show that the users have the ability to upload a custom avatar image. The feature use the endpoint /api/v2/users/me/avatar to do so.

![upload_doc](https://github.com/mathis2001/Offensive_Labs/assets/40497633/bb74dde7-4624-419a-bc83-ff0475f87d82)

Thanks to this, we know that the endpoint use the following json parameters:
```
{
    "filetype":"string",
    "content":"string"
}
```
As we doesn't know more, we have to check the attended working of the endpoint.

![try1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/9daaa974-9b2c-4165-9ec5-cf1ec1e29e68)

The errors seems generic and doesn't leak much information but as we know that the server is waiting for a file we can try to send a MIME type as filetype.

![try2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/1a901c29-6616-48a2-a722-3ce225291cbc)

Then we get an error saying that the server can't decode the base64. It may mean that the content need to be base64 encoded.

![try3](https://github.com/mathis2001/Offensive_Labs/assets/40497633/c7280df1-2640-4f7f-b5f3-29bf46d62212)

After encoding the content, we get a success message so we have found the attended usage of the endpoint. Our goal now is to find a way to upload malicious files through it so we try to change the MIME type for a potentially dangerous one like "text/html".

![try4](https://github.com/mathis2001/Offensive_Labs/assets/40497633/c31a63f1-fd19-4cd2-a52b-5415c622b70d)

Unfortunately, It doesn't seems to be permitted. But what if the server does only check if the filetype is an image by verifying the start of the MIME type.

![try5](https://github.com/mathis2001/Offensive_Labs/assets/40497633/2a79bf3a-80d8-4852-b44c-10c07b02195f)

Indeed, the server use the end of the MIME type to determine the file extension and generate a random file name with it but doesn't check the consistency of it leading to bypass the MIME type check and upload arbitrary file types. (The flag is in the X-Flag header)

## Eighth flag ([Race Condition](https://cwe.mitre.org/data/definitions/367.html))

An other feature needing to be authenticated is the account deletion feature. The documentation say that the feature allow to delete an account by his email but their is no check on the user sending the request.

![send_link](https://github.com/mathis2001/Offensive_Labs/assets/40497633/1aa26366-4936-480f-8c69-81a3c2ea99b9)

Anyway, it isn't a direct deletion because it use a confirmation link, so we cannot exploit it as it is.

**note**: Having the email content in the HTTP response is only to make it easier.

So first we have to find a way to exploit it, you will probably think first about a Host Header Poisoning and it's a good idea.
Let's try different injections, here is a list of headers we can use for this:

```
Host: evil.xyz
X-Forwarded-For: evil.xyz
X-Forwarded-Host: evil.xyz
X-Host: evil.xyz
Referrer: https://evil.xyz
Origin: https://evil.xyz
```

![Header-poisoning](https://github.com/mathis2001/Offensive_Labs/assets/40497633/5a7bfb35-6f0f-4d22-a2be-05ca24680504)

Unfortunately, no one work and even if it worked, their is few chances that a victim click on a deletion link that is not coming from himself.

An other thing that we could try is to bruteforce json parameters to find a potential hidden "test/debug" parameter like "link" or "href" but their is none.

But Now, if you look closely to the generated links generated while fuzzing, you will see that two consecutive requests generates exactly the same link. 

![token](https://github.com/mathis2001/Offensive_Labs/assets/40497633/4f421752-154d-49d2-b397-847a5002b844)

It may mean that the token generation is time-based, and if it is the case, it could be possible to generate the same token for two different users meaning that it could be possible to confirm arbitrary users account deletion.

So now we have to find an other user to test our scenario and we have one in our user details.

![manager](https://github.com/mathis2001/Offensive_Labs/assets/40497633/bf223052-5aa9-4441-9ac0-3ecd091782c8)

Jane Smith is the manager of John Doe whose email is john.doe@example.xyz. A little bit of guessing and we have our test email. (jane.smith@example.xyz)

We can now use the "Group Tab" feature of burp suite (or the intruder or consecutive curl requests) to generate consecutively a deletion link for our user and Jane Smith.

![flag8](https://github.com/mathis2001/Offensive_Labs/assets/40497633/cde768b7-bbbf-4174-8b69-771ba07c1830)

## Ninth flag ([API6:2019 - Mass Assignment](https://owasp.org/API-Security/editions/2019/en/0xa6-mass-assignment/))

This flag is hidden in the account creation endpoint, so first, let's take a look at the documentation.

![addaccount-doc](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a4e1fa72-191f-46cb-bc84-563fa2641d90)

We have the needed parameters to try to create an account. So, let's give it a try.

![try1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/dfdc688a-9dda-4505-8924-e380864b7313)

The first try say us that the endpoint need a professional email linked to the company domain (example.xyz)

![try2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/8be3459a-9b80-4357-86bb-e95a0d5ea86c)

The second try send back a 403 code saying us that only admin users can create accounts. Here we can use the JWT vulnerability seen before, but their is an other option.

By looking closely to the documentation, you will see the following line:

![clue](https://github.com/mathis2001/Offensive_Labs/assets/40497633/293694d5-aca2-4288-952c-92727efdec21)

This clue may mean that this var can be tampered in a way that the server think our current user is an admin user (it could maybe being overridden by a user input)

Let's check this scenario by fuzzing this parameter with the Json parameters wordlist used before.

![intruder](https://github.com/mathis2001/Offensive_Labs/assets/40497633/7549ac4c-d010-4ae6-8f6d-14e569bc12eb)

![isAdmin1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/98e2711a-aebd-4008-a583-eeea826447b6)

And we were right, the "isAdmin" var value can be replaced by an arbitrary value.

## Tenth flag ([A04 Conception non sécurisée - OWASP Top 10:2021](https://owasp.org/Top10/fr/A04_2021-Insecure_Design/))

This flag can be find via the /api/v2/users/me endpoint (PATCH method) allowing to modify the information in your current profile. As for the previous vulnerability, the first thing is to check the documentation. 

![edit-user-doc](https://github.com/mathis2001/Offensive_Labs/assets/40497633/e42869aa-103f-44ff-8ddb-8c74487bab79)

So the first thing to do is to just try the example given in the doc.

![try1](https://github.com/mathis2001/Offensive_Labs/assets/40497633/f45bedd3-5029-43ed-8a93-be1cb459eab5)

Ok, so we have a first error saying that we cannot change our role which is normal as we are not an admin user but it is not interesting for us as we already know that we can easily escalate privileges through the JWT vulnerability.

Let's try without the role parameter.

![try2](https://github.com/mathis2001/Offensive_Labs/assets/40497633/f7adda7c-ba78-4cdc-aff6-b46d72d2bac4)

Okay, it still a normal behavior, next step is to try to change our user email address.

![try3](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a32d00ea-c01f-4de6-a377-55130ecc55e8)

Interesting, unlike the account creation feature, the new_email parameter does not seems to check if the provided email is a company email.
It might imply a bigger impact if their is no email validation at all. Let's check if we can change our email with an email already existing like jane.smith@example.xyz.

![try4](https://github.com/mathis2001/Offensive_Labs/assets/40497633/aa0dfc13-a951-4b74-a6f4-de89cd89069d)

No error, so it seems that an account takeover is possible, the last thing to do is to check the result.

![flag10](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a20f40c9-1df7-4cdd-b84f-27e0c58332be)

![john](https://github.com/mathis2001/Offensive_Labs/assets/40497633/a5078d93-d297-4acd-8b18-40e9cd60f936)

Jane's account information have been replaced with our information and the John's account doesn't exist anymore with the previous email.
ATO confirmed !







