# Limitations and Known Bugs

We had 4 big limitations to the progress of our project:
1. Firebase can't hold videos because they go over a certain size threshold which led to us having to redirect to Azure, where we stored our videos
2. When we first started to connect our firebase database. We were creating a storage bucket, but we hard coded the ID for the storage bucket, so instead of making a new bucket each time, we were editing the one bucket 
3. We were experiencing issues with some imports since we were using angular 2 from last semester. We had to to make the jump up to angular 7 to fix that problem
4. We experienced issues with time available to allocate to the project with a lot of other overlapping projects. 

***

## **Known Bugs**

### Videogular
When the videoplayer is ran in a browser, inspecting the site will show that there is an infinite loop occurring which is throwing an error. After researching the error message, it became clear that there is a bug with the media player. It doesn't actually cause any problems with playing the videos, it's something that can be ignored until the bug has been fixed. The bug will be recurring alerting the developer that the source of the video cannot be found, but yet the video player works just fine so it isn't something to worry about. 
The Videogular github currently tells us there is 77 issues reported by many different users of the package.
[Videogular Github](https://github.com/videogular/videogular2)

### Video size 
The app currently seems to struggle with videos that are large in size. I haven't spent too much time looking into the issue yet to discover if the problem is occurring because of pulling the file from the storage facility takes a long time or if it is a problem with the video player. I have compressed a few of the large video files which seems to help with the loading time for now. 

### YouTube Videos 
I thought it would have been an ease of convenience for us to be able to use YouTube videos as the source so we could have linked other videos and tutorials we thought were helpful with our course material. Unfortunately, Videogular doesn't support this as of now but they seem to be looking into allowing this in the future.  