# Deploying you own Gnome Network

Using [Docker](https://www.docker.com)!  
The purpose of this article is not to babysit the user through the setup, some things are assumed to be installed ([npm](https://www.npmjs.com/)) or within the user's immediate understanding (git, Docker).

## Dependencies:

- A [Neo4j](https://neo4j.com/) database. Either install it yourself or quickly deploy one with its [docker image](https://hub.docker.com/_/neo4j/).
- An [Amazon Web Services (AWS)](https://aws.amazon.com/) account.
- An [AWS Simple Queue Service (SQS)](https://aws.amazon.com/sqs/) endpoint.
- An [AWS Simple Notification Service (SNS)](https://aws.amazon.com/sns/) endpoint.
- Credentials for an [email sending service](https://community.nodemailer.com/2-0-0-beta/setup-smtp/well-known-services/).
- Credentials for [Facebook Login](https://developers.facebook.com/docs/facebook-login).

## Step 1: Get the code

~~~ {}
git clone https://github.com/iampossible/gnome.git
~~~

## Step 2: Get the server

~~~ {}
docker pull impossible/gnome-api
~~~

## Step 3: Prepare configuration

Follow the configuration specification ([`configs.yml`](https://github.com/iampossible/gnome/blob/master/configs.yml) in the repository's root) to create a JSON file named `server.prod.json`.

## Step 4: Prepare templates

Email templates should be overridden as they contain references to [Impossible People](https://app.impossible.com/).  
Create a directory with the following structure:

~~~
templates/
├── inviteEmail.html
├── recoveryEmail.html
└── welcomeEmail.html
~~~

Each template's text will be formatted according to [javascript's template literals](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Template_literals).
See [`EmailService.js`](https://github.com/iampossible/gnome/blob/master/api/src/middleware/EmailService.js) and [`EmailWorker.js`](https://github.com/iampossible/gnome/blob/master/api/src/workers/EmailWorker.js) to see which variables you can include in your templates.

## Step 5: Deploy using docker

At this point, you are expected to have a JSON config file and a templates directory.
Run the docker image you compiled using those with:

~~~
docker run -d -e "GNOME_ENV=prod" -v $(pwd)/server.prod.json:/usr/src/api/src/config/server.prod.json:ro -v templates:/usr/src/api/templates:ro impossible/gnome-api:latest 
~~~

And your Gnome server should be running smoothly.


# Building an app for your own Gnome Network

Using [Ionic](http://ionicframework.com/)!  
After setting up your server, you'll want an app to go along with it.  
The app code resides under the [`ionic-app`](https://github.com/iampossible/gnome/tree/master/ionic-app) directory.

## Step 1: Create configs

Create an environment configuration file [`ionic-app/config/environment-prod.ts`](https://github.com/iampossible/gnome/tree/master/ionic-app) based on the configuration specifications ([`configs.yml`](https://github.com/iampossible/gnome/blob/master/configs.yml) in the repository's root).

## Step 2: Rebrand

Replace the logo and splash screen in the [`resources dir`](https://github.com/iampossible/gnome/tree/master/ionic-app) with your own artwork.

## Step 3: Replace the legal pages (Privacy Policy and Terms And Conditions)

Replace the [PrivacyPolicyPage.html](https://github.com/iampossible/gnome/blob/master/ionic-app/src/app/pages/ProfilePage/SettingsPage/PreferencesPage/PrivacyPolicyPage/PrivacyPolicyPage.html) and [TermsConditionsPage.html](https://github.com/iampossible/gnome/blob/master/ionic-app/src/app/pages/ProfilePage/SettingsPage/PreferencesPage/TermsConditionsPage/TermsConditionsPage.html) pages with your own legal wordings.

## Step 4: Build the app

~~~ {}
ionic resources

ionic state reset

GNOME_ENV=prod ionic build --release android

# or

GNOME_ENV=prod ionic build ios
~~~