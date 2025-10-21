## Prerequisites

To run this application locally, you'll need `Java 21` and `Node 24` installed. For the most precise version numbers, always refer to the `.tool-versions` file in the project root. You'll also need an OpenID Connect (OIDC) provider for user authentication, which we'll cover next.



## Setting up an Authentication Provider

This application relies on external OIDC providers for user authentication and does not manage user accounts internally. You'll need to configure one to enable login.

For quick testing, consider these options:
*   **AWS Cognito:** A cloud-based service with a generous free tier.
*   **Keycloak:** A self-hosted alternative if you prefer local control.

Regardless of your choice, ensure the **Authorization Code Flow** is enabled. You will also need to obtain a `client id` and `client secret` from your provider, as these will be used in the backend configuration.


### Starting the Backend

Before starting the backend, you need to configure a few environment variables. The recommended and easiest way is to
create a file named `application-secrets.yml` in the `backend` directory. Alternatively, you can set these variables
directly in your environment.

Here are the required variables:

```yaml
OAUTH_ISSUER_URI: <Your OIDC provider's issuer URI, e.g., https://cognito-idp.eu-central-1.amazonaws.com/eu-central-1_XXXXX>
OAUTH_CLIENT_ID: <The client ID obtained from your OIDC provider>
OAUTH_CLIENT_SECRET: <The client secret obtained from your OIDC provider>
EMAIL_WHITELIST: <A comma-separated whitelist of email addresses that should receive email notifications>
ADMIN_EMAILS: <A comma-separated list of email addresses with administrative privileges>
```

Once configured, navigate to the backend directory and run the following commands. This will start the backend on port
8091 using a SQLite database, activating the local and secrets profiles:

```bash
cd backend
./gradlew bootRun --args='--spring.profiles.active=local,secrets'
```

### Starting the Frontend

To start the frontend, navigate to its directory and run these commands. The frontend will then be accessible on port
8090:

```bash
cd frontend
npm install
npm run dev
```


### Using a custom Host

If you want to test the application on other devices in your local network, you might want to specify a custom host. For example this could be `macbook`, which is configured in your router to point to you development laptop. To do so add the following configuration to your `appliction-secrets.yml` in the backend:

```
server:
  host: macbook

frontend:
  host: macbook
```

And create a `.env.local` in the frontend containing:
```env
VITE_HOST=macbook
```

Also keep in mind, that you OIDC client needs to be configured to allow your custom host as redirect URI.