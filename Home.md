## Welcome to the GPXU - Strava-GPX-Uploader wiki!

Source of steps: https://stackoverflow.com/questions/52880434/problem-with-access-token-in-strava-api-v3-get-all-athlete-activities 

To run this app you need an access token with write scope. Which you then put in your `config.json` file.

There are three basic steps to get this.

### 1
First you need to access your developer account at [Strava developer](https://www.strava.com/settings/api)

Create a developer account and log into the account.

On the developer site create / register an application.

From here you'll need 
 - **client id**
 - **client secret**


Put the URL below into you browser but change `[YOU_CLIENT_ID]` part to your client id.

https://www.strava.com/oauth/authorize?client_id=[YOU_CLIENT_ID]&redirect_uri=http://localhost&response_type=code&scope=activity:write,read

### 2

You'll be redirected to an empty localhost page, copy the code from the new URL in the address bar:

Copy the code, the numbers and letter between `..&code=` and `&scope`

http://localhost/?state=&code=[COPY_THIS_CODE]&scope=activity:write,read

### 3
For this step you need to make `POST` request. For this you could use [Postman](https://www.getpostman.com/) for instance.

In the next step you'll need your `client id`, `client secret` and the `code` you just copied. 
 - Change the **[YOU_CLIENT_ID] [YOUR_CLIENT_SECRET] [YOUR_CODE]** for your values and run:


https://www.strava.com/oauth/token?client_id=[YOU_CLIENT_ID]&client_secret=[YOUR_CLIENT_SECRET]&code=[YOUR_CODE]&grant_type=authorization_code

In the response you'll find the ` "access_token": "[YOUR_ACCESS_TOKEN]"`

Copy the `[YOUR_ACCESS_TOKEN]` into the `config.json` put your acces token in the `YOUR_ACESS_TOKEN_GOES_HERE` part of `"accessToken": "YOUR_ACESS_TOKEN_GOES_HERE",`
