# Technologies
This describes the technology and libraries used to build this application. 
I will provide links to websites and articles that helped me with choosing these technologies and where I got my information from. 

***

### AngularJS
AngularJS is a JavaScript framework written in JavaScript. Reuse your code and abilities to build apps for any deployment target. For web, mobile web, native mobile and native desktop.

***

### Firebase 
The Firebase Realtime Database is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. Store and sync data with a NoSQL cloud database, Firebase lets you build rich, collaborative applications by allowing secure access to the database directly from client-side code.


**Why**

We used Firebase mostly because we wanted to try something new, something we have never been taught in class. We knew from day one that we wanted to use Angular to develop a web app as it was a framework we both enjoyed learning in class and we had heard that Firebase simplifies all the backend tasks of an Angular project so it was decided that we build our application around a Firebase database. 

Firebase offers more features other than providing a database, it can also deploy your app and gives your project a subdomain on the firebaseapp.com domain by giving you a URL that anyone can access and see your app live. 

Storage was another feature that I attempted to use to store the videos on. Once you upload a video to your Firebase Storage, you are giving a link that it can be accessed by. Unfortunately, after learning the hard way of hours of trying to make it work, I discovered that Firebase isn't suitable for large files and some of the videos we wanted to upload were quite long.

***

### npmjs
npm is the world’s largest software registry. Open source developers from every continent use npm to share and borrow packages and code with any other npm user, anywhere.

***

### HTML5
HTML5 is the latest evolution of the standard that defines HTML. It's actually three kinds of code: HTML, which provides the structure; Cascading Style Sheets (CSS), which take care of presentation; and JavaScript, which makes things happen

***

### Videogular
The HTML5 video player for AngularJS. It is a video application framework for desktop and mobile powered by AngularJS. Videogular is a media framework written in Angular 2+. With Videogular, you can play HTML5 video, audio, or any other content that you want

***

### Links and References
[Firebase Quickstart](https://firebase.google.com/docs/firestore/quickstart)
[Firebase Tutorial](https://www.techiediaries.com/angular-firestore-tutorial/)
[Angular Firebase Tutorials](https://angular-templates.io/tutorials/about/angular-crud-with-firebase)
[Videogular Github](https://github.com/videogular/videogular2)
[Videogular Tutorial](https://www.toptal.com/angular-js/angular-video-player-videogular)