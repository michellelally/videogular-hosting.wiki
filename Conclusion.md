# Conclusion

### Firebase for beginners

We struggled for quite some time with many of the different problems of not knowing how to use Firebase and self teaching. 

First it was installing the right packages for the version of Angular you have installed. We were trying to build an app by following a YouTube tutorial but it kept giving error after error. Then when reading the video description, I seen Angular 2 and had a feeling we weren't using that version anymore so checked our machines and seen we were using Angular 7. Problem solved!

But then it was permissions. Kept getting nothing back from the database, except for 'Access Denied' errors. We got stuck on this for a couple of weeks but eventually I created a new database from scratch with different initial setup settings and it was up and running with no more errors. 

I found a nice tutorial online on setting up CRUD (Create, Read, Update, Delete) with Firebase. It was easy to follow and got us set up very well. In the tutorial, they showed how to read and delete, but not create or update so we had to use our heads for that. I found it very hard to find a similar tutorial online to the one I had completed, all the tutorials were done so differently and I didn't want to try starting again after getting 2/3rds of the way there.

Then we debated switching to MySQL so we could still be learning something new since we haven't used MySQL with Angular in any of our modules. Just before we were going to make the switch, not that long before the deadline, I figured out the problem with adding to the database.

The documents in the database need a unique ID which I thought was automatically generated when trying to post data, but I was wrong and I had to generate a unique ID in the code and pass it to the database. I done this using a get current date and time method since this should never be the same

After all the problems Firebase threw at us, I'm happy we kept with it and got to learn how to use this tool. It really does eliminate a lot of the backend code the developer has to provide and it made things simpler, once you know what to do. I would recommend using Firebase, but to keep these problems I had in mind while setting it up.

***

### Storage for large files 

When we first decided to make a Video Hosting App, we didn't really think it through. We thought that it would be possible to store the video in the database to be proven extremely wrong. In class, we had just been shown how to store BLOBS using MySQL so we presumed it would be feasible to do the same with Firebase. After a few meetings with our Project Supervisor, we became aware it is impossible to store videos in a database and were informed we would need some cloud storage for them instead.  

Once we had the database up and running, I was using dummy video samples to test the video player. Everything was running smoothly with the sample videos so then it was time to play videos that I had stored locally on my machine. 

As I mentioned earlier, Firebase storage was considered until I discovered it's only useful for storing very short videos and small files which was no use and most of the other online storage services required payment which we tried our best to avoid.

Many Google searches later, Azure's name was mentioned for storing Blobs for large files which was exactly what we needed and you're given a certain amount of storage for free when you first sign up. 

I only ran into a small problem at the beginning which was another permission issue. The CORS rules settings on the storage account must be updated to allow access to Blobs and Files. Entering a '*' into each of the boxes, except for Allowed Methods which should only be GET and HEAD as you don't want to allow anyone to write to the storage account, fixed this problem.