Welcome to the musync wiki!

**Overview**
<br>
A web-based synchronized music player featuring public and private group sessions to listen to music in sync with users. Users will be able to queue up songs from Spotify music platform to which the songs and playlists will be synced for everyone within the session. The group sessions will include a real-time chat functionality for users to communicate.

**Site Structure**
1. Home
1. Registration
1. Login
1. Create/join sessions
1. Browse public sessions
1. Session with embedded music player and chat

**Technologies**
* LEMP (Linux, NGINX, MySQL, PHP) Stack
* Code hosting and CI: Gitlab
* Front-End Framework: Bootstrap, Vue.js
* Back-End Framework: Laravel
* APIs: Spotify API, Twilio API
* Database: MySQL hosted on Google Cloud SQL
* Operating System: Linux (Ubuntu) hosted on Google Compute Engine

**Internal and External Service**
<br>
Our application will interface with one internal service of a database server maintained by our group. Our application will also interface with external services including Spotify API and Twilio API.

**Authentication**
<br>
Our application will use the authentication service provided by Laravel. Users of our application must login to access the functionalities.

**Database**
<br>
Our application will be connected to a MySQL database server hosted on Google Cloud SQL which will be maintained by our group. The database will include models comprised of users, songs, playlists, sessions, and chat messages.

**Front-End**
<br>
Our application will be using Bootstrap and Vue.js.

**Back-End**
<br>
Our application will be in PHP using Laravel as our full-stack framework.