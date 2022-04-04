# Quickstart

In order to get started locally: 
1. Clone the repo: `git clone https://github.com/RiceAstroparticleLab/xenon-users-web.git`
2. Add a `.env` file with all the required environmental variables
3. From the root directory run `npm start`
4. If running locally open `http://localhost:3000/` in your browser. Otherwise, check `https://xenonnt.lngs.infn.it/shifts/` and hope everything is right.

## Required environmental variables

In the root directory, create a file called `.env` that contains the following values:
```
MONGO_LOCAL_URI=""
DAQ_MONGO_URI=""
CALLBACK_URL=""
GITHUB_CLIENT_ID=""
GITHUB_SECRET_KEY=""
SLACK_INVITE=""
NOTIFS_ACCOUNT=""
SMTP_HOST=""
SMTP_PORT=
CHRIS_EMAIL=""
CB_EMAIL=""
ZE_EMAIL=""
ADMIN_EMAIL=""
EXPRESS_SESSION=""
PERSONAL_ACCESS_TOKEN=""
LDAP_BIND_DN=""
LDAP_BIND_CREDENTIALS=""
LDAP_URI=""
GENERAL_LOGIN_PW=""
PORT=
ERROR_FILE=""
```
For more info on how to get the necessary values for these, please see the tab on Environmental Variables.