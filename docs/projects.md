# Projects

## Water Skipper

![The Water Skipper moving in the iRobotics fishtank on ECE 395's demo day.](https://apawate.github.io/waterskipper.png){:height="800"}

The Water Skipper is an aquatic mobile lab that can collect and store water quality data. Using a pair of propellers, it's also able to move across a body of water and track multiple different data points as it moves. I built the prototype shown above with [Maya Cheshire](https://www.linkedin.com/in/mayacheshire/) (with whom I also collaborated on Tipsy, shown further below) in UIUC's ECE 395 class, which is a really cool class that's basically Senior Design without any of the bureaucratic fussing. 

The Skipper has four onboard sensors: a pH sensor, a turbidity sensor, a water conductivity sensor and a temperature sensor. They are all connected to an STM32 microprocessor, which converts the sensor data into human-readable units and writes it to an SD card. A separate subsystem similar to that used in an RC car allows it to move and turn.

This past semester, we focused on getting the robot to perform its most basic functionalities, and we succeeded in doing so. Having proven its success as a data-gathering device, though, we now turn to the next logical step: how can this data be put to practical use? By tracking the concentration of pollutants in a given body of water and drifting towards the areas that report the highest values, our robot has the potential to reliably locate sources of pollution in nearly any watershed, no matter how remote. All it needs, really, is a GPS sensor to be able to perform this task. Stay tuned to this page as I continue working on this exciting next step for the Water Skipper!

[Take a look at our final report on the Water Skipper from ECE 395 in Fall 2026!](https://apawate.github.io/ece395report.pdf)

## iRobotics

![Me (far left) and the rest of the now-Junior Combots team at NHRL's June 2026 event.](https://apawate.github.io/juneNHRL.jpg){:height="800"}

iRobotics bills itself as the largest robotics RSO at the U of I, which it is. However, that isn't exactly why I joined it. Among all the clubs that I visited as a freshman at Quad Day and later at E-Night, iRobotics's culture was by far the best. I also found out pretty quickly that they did combat robotics, which was really interesting to me and pretty much guaranteed my participation in the club.

In iRobotics, each graduation class builds its own 30lb combat robot. For the past three years, I've had the privilege of working with some of the brightest minds in my cohort to build two such contraptions: [FSH](https://brettzone.nhrl.io/brettZone/v2/b/fsh) and ΛNGLRFSH. FSH uses a large vertical spinner to destroy opposing robots, while ΛNGLRFSH uses a spinning weapon attached to a swinging arm to do even more severe and localized damage.

FSH's debut at Robobrawl 2025 still stands as the best first-year showing of any iRobotics team in the history of the club! Since then, we've had mixed results, with our best finishes being the quarterfinals at NHRL and fifth place at Robobrawl. ΛNGLRFSH is still very much under development, but we will be running it alongside FSH at this year's Robobrawl. Speaking of...

## Robobrawl

![The iRobotics teams pose for a picture at Robobrawl 2025.](https://apawate.github.io/robobrawl.png){:height="800"}

Robobrawl is the largest 30lb combat robotics tournament in the world! It's been hosted for twelve years now on the campus of the University of Illinois Urbana-Champaign. Every spring, we invite hundreds of students and hobbyists from across the Midwest to bring their 3lb, 12lb and 30lb robots to our event, and they show up without fail each time. Our 2027 event is shaping up to be the best one yet, and you can find out more about it at [robobrawl.illinois.edu](https://robobrawl.illinois.edu)!.

I've been the president of Robobrawl since May 2026, when I was elected to it. This is actually a position that I've wanted for nearly ten years, ever since I saw [Kraken catch fire](https://youtu.be/wCRUqH1Brkc?t=1211) at Robobrawl 2017! It's still pretty surreal for me to find myself at the helm of a competition that I've followed for so long and that, in many ways, spurred my interest in robotics and made me the engineer that I am today.

Being president isn't all sunshine and roses, though. Robobrawl takes a massive amount of time and energy to hold every year. Building the arena alone is a Herculean task that pretty much requires a few dozen people to commit the better part of a week in early April to manual labor. Planning logistics for hundreds of people from across the country -- and sometimes, the world -- is somehow even harder than that. And, of course, there's the perennial issue of safety; we haven't ever had any unsafe events occur at Robobrawl, but we've had to pour thousands of dollars into arena upgrades each year to ensure that our winning streak continues into perpetuity. In the end, though, those two days of absolute mayhem in April are well worth the struggle!

## GEM E2 Autonomous Vehicle

<video controls playsinline preload="metadata" style="max-width: 100%; height: auto;">
        <source src="{{ 'obstacle484.mp4' | relative_url }}" type="video/mp4">
</video>

This is a project that I'd wanted to do for years. I even wrote about the class associated with the GEM E2, ECE 484, in my application essay to UIUC back in senior year of high school. At long last, I got to take part in it with two of my friends in Spring 2026!

My main responsibility on the GEM was developing the obstacle detection algorithm for our car. I wanted to do this only using LiDAR, both as an added challenge for myself and as a way to see how feasible a LiDAR-only autonomous robot might be. LiDAR outputs distance values by default, so the initial version of the algorithm was pretty simple: I created a bounding box approximately the size of the lane about ten feet from the GEM's LiDAR sensor and had the car publish to a `stop` topic whenever an obstacle was found within that box.

Soon, however, I realized that my algorithm wouldn't work very well on turns, especially if there were obstacles that lay just outside the turn. These obstacles would be impossible for the car to hit but would fall within its bounding box nonetheless, causing it to stop unnecessarily. To solve this, I had my obstacle detection code read the waypoints from my project partner's lane-following ROS topic. I then translated those waypoints to points in the LiDAR frame of reference and plotted a spline across them. Finally, I remade the bounding box such that it had curved edges fitted to either side of this spline. The result worked beautifully!

Inspired by my experience working on the GEM, I applied to become a Course Assistant for ECE 484 in Fall 2026. The experience of being a 484 CA was almost as fun as the experience of taking the course itself; through countless hours at the Autonomy facility, I both got to relearn some of the autonomy knowledge I'd lost over the summer and teach that knowledge to other students. The best part, of course, was seeing their cars successfully navigate the course for the first time!

## Stepper MIDI

<video controls playsinline preload="metadata" style="max-width: 100%; height: auto;">
	<source src="{{ 'cashewmidi.mp4' | relative_url }}" type="video/mp4">
</video>

Stepper MIDI is definitely one of the most entertaining projects that I've made so far in my time at the U of I. It was the capstone for my work with [Ethan Pikscher](https://www.linkedin.com/in/ethanpikscher/) in ECE 385, UIUC's introductory FPGA class. We used the FPGA, an aptly-named AMD Spartan-7 Urbana Board in this case, to play MIDI files with stepper motors. But how, exactly, did we do this?

A singular stepper motor, true to its namesake, rotates in discrete *steps*. Each step causes the entire motor to physically pulse; therefore, if rotated at a desirable speed and placed on an appropriately "echoey" medium, a motor can play a note. The elegant thing about this is that a stepper motor's speed corresponds to a note of the exact same frequency: for example, rotating a motor at 440 steps/second produces a note at 440 Hz, or middle C in music terminology. 

Ethan wrote the FPGA SystemVerilog drivers to control the steppers, so I won't delve too deep into those. They were pretty cool, though, and worked really well. Furthermore, the SV interface that we used to link the drivers to the MicroBlaze microprocessor allowed me to simply pass the motors a frequency value without having to worry about complicated EE stuff.  

Parsing the MIDI files in C was not so simple. Each MIDI file starts with a header that encodes certain information about the resulting song, and parsing that header and the ensuing notes and tracks was quite a large headache to implement correctly. Once I figured that out, though, the rest of my work was incredibly fun. One of the coolest features that I managed to implement was multiplexing the tracks on the motors: this meant that our system could theoretically play any number of tracks at the same time using just a few motors. At one point, I spent perhaps 19 straight hours working on this project purely out of my own accord.

Ethan and I are now trying to port this project onto a smaller FPGA so that we can just kinda keep it around for fun. If that works out well, I'll post here about it! 

[Read our final report from ECE 385 about the Stepper MIDI project!](https://apawate.github.io/ece385report.pdf)

## Tipsy

![Tipsy after Robot Day 2025.](https://apawate.github.io/tipsy.jpg){:height="800"}

"Tipsy" is the name of the one-pound antweight flipper robot that I'm currently working on with Maya Cheshire, also a student at the University of Illinois. It uses a 35kg servo for lifting purposes, along with a pair of Repeat Robotics Brushed MK2s for driving and a Malenki Nano HV to put everything together. We designed the robot in Fusion and printed it with PLA filament. There are many characteristics of Tipsy that we optimized when CADing; for example, all four sides are chamfered and low to the ground to deflect hits and make sure that we don't get karmic revenge in the form of someone flipping *us* over. We also implemented a dustpan-shaped flipper attachment to give the robot a wide catchment area, actuating the whole setup with a double-pivot mounted linkage. 

Competitions so far have been interesting but overall very fun. We've gone to too many of them to count, and our experiences have ranged from barely being able to keep the top plate on the robot at our first competition to placing in the top 5 at every event we've participated in since November 2025. Winning aside, it has been a tremendous learning experience for both of us. For example, we've realized the importance of having an accessible switch mount on the top plate of the robot to turn it on and also the power of using captive nuts instead of heat inserts to more securely hold the robot together.

I also have a second robot in the works. It's pretty low-key right now, but the goal is to make the world's first meltybrain combat robot without a dedicated microprocessor for translation. Stay tuned!
