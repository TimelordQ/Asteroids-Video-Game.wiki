Welcome to the Asteroids wiki!

Hey there, I've created this project as a labor of love to explore game development from the ground up focusing on the older school games like this one, one of the first games I ever played in the arcade. 

It proved to be a heck of a lot more complex than I anticipated, in part because of inertial forces and acceleration, which made the rudimentary AI for the UFO surprisingly easy to develop in contrast.

In any case, please use this space to discuss implementational ideas for resolving some of the obvious issus around my approach. 

Here's what I'd like to hear your ideas on:

I'd like to remove ALL dependencies for this project, and have all assets contained within a single executable without resources of any kind. Wave files and my approach to audio was a series of compromises I had to make when my first approach was fraught with disaster:

My first approach for audio was to mathematically generate the audio/wave file by eyeballing the sounds from the original game, obtained from Youtube videos - in Audacity, and then recreating those wave forms through a series of mathematical function. While I met with some success with the background noise, I immediately came across problems with wehich introduced me to pitch variance with saw/sine waves, so I approximated the background noise loop - a simple up and down note - as best as I could by inserting random noise. 

The sounds immediately became more complex, and while I could reproduce the wave form, I couldn't reproduce the pitch well and the early digital sound effects which - well - let's just say led to a great deal of frustration and me shelving the project for a week. When i finally came back, I was able to reproduce another sound fairly inaccurately - the projectile, but it all went downhill from there. 

That's when I had problems with the native SoundPlayer library, which can't play a background sound loop at the same time I fire a projectile, despite creating different instances and setting the play mode to async, and after working with this and another native Method - MediaPlayer - which could have solved the problem but played no sounds whatsoever, no matter how hard I tried, I finally relented and tried to include DirectX sound libraries, which also didn't work, and after considering using my computer as a toaster for several hours... 

I downloaded NAudio and got my audio functioning by taking sample snippets of the orignal arcade game and including those here. 

I'm not proud of this software equivalent of "Can't Touch This" sampling of the original Rick James song in order to get this somewhat in the bag as a first pass release, but... That's where you might come in. 

My goal and what I will consider for this project to be complete is this: 
I must have zero (0) dependences on external dependencies which also includes libraries and using only native .net code and .net libraries. That means, NAudio has to go away, the wave file dependency has to go away - replacing the wave files with mathematically generated sounds that play when they're supposed to using native libraries and functions... 

EVENT if it's a dirty hack (eg: Drop to Assembly, unmanaged code, API calls to windows native libraries) to achieve it. I'm fine with that. 

So. With that said. Let the Wiki'ing commence. 

And thank you in advance