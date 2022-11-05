This is the first step in building my project. Since the setup process follows the guide in Google Cloud Console, I still feel interested in this journey.

The first thing I need to do is create an organization in the Google Cloud Platform. I like Google's way to structure resources as a hierarchical model. 

The first problem I encountered is choosing between the Cloud Identity and the Google workspace account. Since they are almost the same in terms of resources in Google Cloud Console, I decided to go with Cloud Identity because I don't need many Google workspace services like Gmail, drive at this moment. See more here: https://support.google.com/cloudidentity/answer/7319251?hl=en

I did follow the recommendation of Google for some default service accounts with the right roles. The next thing I notice is after linking my new Firebase project with the Google Cloud project, there are some new service accounts were created, one of them named "firebase-adminsdk". Another special one is "App Engine service accounts". The Google App Engine uses this service account by default when interacting with other Google Cloud services, such as Cloud Storage and Datastore, in the form of [application default credentials](https://cloud.google.com/docs/authentication/application-default-credentials).

The next important thing is the [default GCP resource location](https://cloud.google.com/firestore/docs/locations#default-cloud-location) since we can not change it later.

The next thing is reading over all documents of Firestore and watching this fantastic series: https://www.youtube.com/playlist?list=PLl-K7zZEsYLluG5MCVEzXAQ7ACZBCuZgZ. This awesome series made me forget that I should do this work later :D the database is later, I need to set up the infrastructure and architecture first. But again, this series is great.

Here are the next steps:
- Add Firebase to the project
- Deploy the first dev environment site ✔️ 
- Research to support multiple sites with Firebase hosting: https://firebase.google.com/docs/hosting/multisites ✔️ 
- Structure to support multiple sites? ✔️ 
- Before go-live checklist
  + [Security checklist](https://firebase.google.com/support/guides/security-checklist?authuser=0)
  + [Launch checklist](https://firebase.google.com/support/guides/launch-checklist?authuser=0)
  + [Restric API key](https://cloud.google.com/docs/authentication/api-keys#api_key_restrictions)






