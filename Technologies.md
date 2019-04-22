# Technology Used
This describes the technology and libraries used to build this application. 
I will provide links to websites and articles that helped me with choosing these technologies and where I got my information from. 

***

### AngularJS
AngularJS is a JavaScript framework written in JavaScript. Reuse your code and abilities to build apps for any deployment target. For web, mobile web, native mobile and native desktop.

**Why**

After learning how to build our own Angular web apps in Year 2 of our Software Development course, many of us were keen to learn more and more about this framework. It can be very complicated to understand the internals, but once you begin to understand, it really simplifies building dynamic web apps. 

It lets you use HTML as your template language and you can extend HTML's syntax to express your application's components clearly. AngularJS's data binding and dependency injection eliminate much of the code you would otherwise have to write. 

As soon as we were give the opportunity to choose what app we wanted to build using any language, technologies or frameworks, we knew that Angular would be our first choice. Building a Video Hosting site became seamlessly simple given the amount of resources available.

***

### Firebase 
The Firebase Realtime Database is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. Store and sync data with a NoSQL cloud database, Firebase lets you build rich, collaborative applications by allowing secure access to the database directly from client-side code.


**Why**

We used Firebase mostly because we wanted to try something new, something we have never been taught in class. We knew from day one that we wanted to use Angular to develop a web app as it was a framework we both enjoyed learning in class and we had heard that Firebase simplifies all the backend tasks of an Angular project so it was decided that we build our application around a Firebase database. 

Firebase offers more features other than providing a database, it can also deploy your app and gives your project a subdomain on the firebaseapp.com domain by giving you a URL that anyone can access and see your app live. 

Storage was another feature that I attempted to use to store the videos on. Once you upload a video to your Firebase Storage, you are giving a link that it can be accessed by. Unfortunately, after learning the hard way of hours of trying to make it work, I discovered that Firebase isn't suitable for large files and some of the videos we wanted to upload were quite long.

***

### HTML5
HTML5 is the latest evolution of the standard that defines HTML. It's actually three kinds of code: HTML, which provides the structure; Cascading Style Sheets (CSS), which take care of presentation; and JavaScript, which makes things happen

**Why**
HTML is the standard markup language for creating web applications. We began learning the language in a module in Year 1 of Software Development to create simple web applications. HTML was a lot easier to learn and understand than the other languages we were learning at the time as the coding is clear, simple, and descriptive. Rather than having to write enormous blocks of complicated code like in Java or C. 

HTML5 makes delivering that multimedia content much easier for the developer, and faster for the user receiving it. It makes placing audio and video content a breeze. It treats that content the same as it would with image tags and is compatible across all platforms which is needed for Angular.

***

### Videogular
The HTML5 video player for AngularJS. It is a video application framework for desktop and mobile powered by AngularJS. Videogular is a media framework written in Angular 2+. With Videogular, you can play HTML5 video, audio, or any other content that you want

**Why**

Angular uses HTML5 which provides users with a video element to stream videos. The video player requires a script to create, play and style the player. Using this has always been simple and easy to use but provided little customizing to suit specific needs. After a few Google searches on using videos players with Angular, I came across Videogular. 

This is a media framework written in Angular 2+. With Videogular, you can play HTML5 video, audio, or any other content that you want. The biggest difference between Videogular and other video players is that you write tags to set up your player instead of JavaScript. It suited our needs of providing the user with many videos and for them to click on which one they would like to watch as building video playlists was a breeze after reading a couple articles

***

### Azure Storage

Azure Storage is Microsoft's cloud storage solution. Azure Storage provides storage for data objects that is highly available, secure, durable, manageable and accessible. It includes data services for storing Blobs, Files and Databases.

**Why**

After learning that it isn't possible to store videos in a database, because of their size, we had to come up with another way of storing our tutorials and screen-casts. Firebase was the first choice since we were already using it for our database, but we discovered it wasn't capable of storing large files. 
A few articles we read suggested Azure Storage so decided to give it a go so I was uploading files and giving a link which was then used to play videos on the app and within no time they were up and running. 

 ***

### Links and References
[Firebase Quickstart](https://firebase.google.com/docs/firestore/quickstart)
[Firebase Tutorial](https://www.techiediaries.com/angular-firestore-tutorial/)
[Angular Firebase Tutorials](https://angular-templates.io/tutorials/about/angular-crud-with-firebase)
[Videogular Github](https://github.com/videogular/videogular2)
[Videogular Tutorial](https://www.toptal.com/angular-js/angular-video-player-videogular)