## Prerequisites

In order to run the application locally, you need `Java 21` and `Node 24` installed. You also need an OIDC provider
for the login. Check the `.tool-versions` file for the exact required versions.


## Setting up authentication provider

This app does not have its own auth management. Instead, we rely on external OIDC providers for the login. 
For just testing things out this can be an [AWS cognito](https://aws.amazon.com/de/cognito/), which has a very
generous free tier of 10k users. If you prefer a self-hosted alternative, you can use a local
[Keycloak](https://www.keycloak.org/). In every case you need the Authorization Code Flow enabled and the 
`client id` and `client secret` set as environment variables. 


## Starting the backend

Before starting the backend locally, you have to set a few environment variables. The easiest way to do this is 
to create an `application-secrets.yml`, but you can also set the variables individually. The following environment
variables are required:

```yaml
OAUTH_ISSUER_URI: <oidc-issuer-uri>
OAUTH_CLIENT_ID: <oidc-client-id>
OAUTH_CLIENT_SECRET: <oidc-client-secret>
EMAIL_WHITELIST: <your-email-address>
ADMIN_EMAILS: <your-email-address>
```

Then use the following commands to start the backend on port 8091 with a SQLite database.
```bash
cd backend
./gradlew bootRun --args='--spring.profiles.active=local,secrets'
```


## Starting the frontend

Run the following commands to start the frontend on port 8090.
```bash
cd frontend
npm install
npm run dev
```