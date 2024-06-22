## Environment Configuration Guide

To configure your application, you need to create a `.env` file with the following variables. Here's a guide on where to find or how to create each of these values.
### Server Configuration
- **NODE_ENV**: Set this to `development` or `production` depending on your environment.
- **PORT**: The port number on which your application will run. Common default is `3000`.

- **CORS_ORIGIN**: The origin that is allowed to make requests to your server. This could be the URL of your 
### Database Configuration
- **DB_USER**: The username for your database. This is typically set up when you create your database.
- **DB_HOST**: The host address of your database. This could be `localhost` if you're running it locally, or the IP address/domain name of your database server.
- **DB_NAME**: The name of your database. You'll define this when you create your database.
- **DB_PASSWORD**: The password for your database user. Set this up when you create your database user.
- **DB_PORT**: The port your database is running on. Common ports are `5432` for PostgreSQL
frontend application 
### Admin User ID
- **ADMIN_USER_ID**: This is the admin user for Firebase. You need to create a Firebase application and then make a user through the Firebase console. Copy the UID of the user to grant admin privileges.

### Firebase Configuration
- **FIREBASE_SERVICE_ACCOUNT_KEY_PATH**: The path to your Firebase service account key file. You can download this file from your Firebase project settings under "Service accounts".
- **PROJECT_ID**: Your Firebase project ID. This can be found in your Firebase project settings.
- **PRIVATE_KEY_ID**: Part of your Firebase service account credentials. Found in the downloaded JSON file.
- **PRIVATE_KEY**: The private key from your Firebase service account credentials. Make sure to keep this secure and do not share it.
- **CLIENT_EMAIL**: The client email from your Firebase service account credentials.
- **CLIENT_ID**: The client ID from your Firebase service account credentials.
- **AUTH_URI**: The authentication URI from your Firebase service account credentials.
- **TOKEN_URI**: The token URI from your Firebase service account credentials.
- **AUTH_PROVIDER_X509_CERT_URL**: The X.509 certificate URL from your Firebase service account credentials.
- **CLIENT_X509_CERT_URL**: The client X.509 certificate URL from your Firebase service account credentials.
- **UNIVERSE_DOMAIN**: The universe domain from your Firebase service account
### Judge API Configuration
- **JUDGE_API_KEY**: Obtain this key from the Judge API service you are using. You need to sign up and get the API key from their website. The Judge API provides a platform for evaluating code in multiple programming languages. Visit their website, create an account, and navigate to the API section to generate your API key.
- **JUDGE_URL**: The base URL for the Judge API. This will be provided by the Judge API service. Once you have signed up and obtained your API key, the service documentation will provide you with the appropriate base URL to use.(judge0-ce.p.rapidapi.com)

