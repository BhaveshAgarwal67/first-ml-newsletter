# Why Self Driving Cars Still Arent Everywhere
In 2019, the CEO of the world's most valuable car company stood on a stage and promised a million robotaxis on the road "next year". "I feel very confident predicting autonomous robotaxis for Tesla next year", Elon Musk said at Tesla's Autonomy Day. Seven years later, you still can't buy a car that will drive itself while you nap. What happened?

## The Fake Hope

In the 2000s, a DARPA funded race sent driverless cars across the Mojave Desert. In the 2004 DARPA Grand Challenge, not a single vehicle finished the 142-mile course, the best car managed about 7.4 miles before getting stuck, and every vehicle eventually crashed, broke down, or gave up. One year later, five cars finished a 132-mile course, with Stanford's (obviously an ivy league) "Stanley" winning in under seven hours. Two years after that, six teams completed a mock urban challenge, obeying traffic laws and negotiating with other moving cars.

If you plotted that progress, 7 miles, then 132 miles, then a whole fake city. In three years, you would have concluded that robotaxis were basically done. That's exactly what a lot of very very smart people concluded (even the ivy league ones). And they were......... *drumroll*........catastrophically wrong about the timeline.

The reason is a concept the ML world has a name for, thanks to Andrej Karpathy (Co-Founder of OpenAI, yes, the company that made ChatGPT): **the march of nines.**

### The March of Nines by Karpathy
When a self-driving demo works 90% of the time, it *feels* like you're 90% done. You're not. You've achieved the *first nine*. As Karpathy says: "When you get a demo and something works 90% of the time, that's just the first nine. Then you need the second nine, a third nine, a fourth nine". And here's the brutal part, **"Every single nine is the same amount of work."**

Think about what those nines mean physically. A system that is 99.999% safe still crashes roughly once every 100,000 miles. Getting from 99% to 99.9% is an order-of-magnitude improvement and it tends to cost as much effort as *everything* you did to reach 99% in the first place. Each nine is a whole new pain in the ass the same size as the last one. 

This is why early progress in driving is such a liar. The improvement curve looks like a rocket at the start and an asymptote at the end. The last stretch is the difference between a car that's "pretty good" and a car you'd let drive your little sister to school. This is where basically all the engineering actually lives.

##### Even dettol can't kill 100% of the germs so how can a 100% safe self driving car be easy to make? Let us try to understand the fundamentals of how a self driving car actually works.

## The 5 Steps to Autonomous Driving
There are 5 steps running constantly in a loop to make the car able to drive itself.  
1. Sensing & Perception
2. Localisation
3. Prediction
4. Planning
5. Control  

These are the 5 steps which if you perfect, you'd have achieved the first 100. (Karpathy might come after you though for breaking his rule of nines)  
Lets go into each of these steps-

### Sensing & Perception
We as humans see the world through our senses like eyes for example, but in the world of robotics, you can't use human eyes for obvious reasons.  
**Sensors** are used by robots, autonomous cars in our context, to convert the state of the world around them to a digital format which computers can understand. Lets see the common sensors used  

##### Cameras
High resolution cameras are something used very commonly in the field of robotics as the hardware is versatile and relatively cheap. Elon's company Tesla relies solely on cameras for the autonomous driving.  
Cameras are really good for running ML models on, the video stream makes it easy for us to use open frameworks like OpenCV (Its a ML library basically used to interpret information from images) to detect obstacles, pedestrians, etc.  
While cameras are good, they still have a major caveat, they can't measure the distance of the object in front of them.

##### Ultrasonic Sensors
Ultrasonic sensors work in a very interesting way, they use sound to measure the distance. They send out sound waves and the waits for the waves to return. The sound waves, when they hit an obstacle, bounce back. The sensor then measures the time it took for the sound wave to return. We know the speed of sound in air, thus by using the distance formula, speed of sound mutiplied by the time taken.

![Sensors on a tesla](tesla_sensors.avif)
Here you can see the different sensors on a tesla.

##### LiDAR
Here comes the star of the show, LiDAR or Light Detection And Ranging uses laser pulses to measure it surroundings. It fires laser pulses in all directions and measures the distance using similar principles to ultrasonic sensor. This is the star as its a very reliable sensor, it works in low light, foggy conditions without any issue. This is the final piece in the 9's puzzle that Waymo uses to win over Tesla which uses just cameras.  

#### Percetion
Perception is turning raw sensor data into an understanding of the world: that's a pedestrian, that's a cyclist, that's a plastic bag (safe to drive through) versus a truck (very much not).

This is where the industry's most famous religious war lives: **cameras vs. LiDAR.**

Tesla bet on a **vision-only** approach, eight cameras, no LiDAR, no radar. Musk's argument is essentially biological: "Humans drive with eyes & biological neural nets, so makes sense that cameras and silicon neural nets are only way to achieve generalized solution to self-driving." He's also called LiDAR "a crutch" and made a cost argument, Tesla's camera suite has been estimated at roughly $400 per vehicle, versus Waymo's full fifth-generation sensor package estimated around $12,700.

Waymo bet the opposite way: **sensor fusion.** Its fifth-generation vehicle carries 29 cameras plus multiple LiDAR and radar units. LiDAR fires laser pulses and times their return to build a precise 3D map of the world and it works in the dark. Radar directly measures velocity and cuts through fog and rain. The idea is **redundancy**: when one sensor is blinded, another still sees. At Google I/O in May 2025, Waymo showed an example where its LiDAR detected a pedestrian in a Phoenix dust storm that the cameras couldn't make out.

Lets see an example demonstration of this. There was a test done by Mark Rober where he placed a wall camouflaged as the surrounding in the way of the Tesla. Lets see the video first-  
![Video of tesla fail by Mark Rober](tesla_fail.gif)
So, what went wrong?  
Simple, the tesla uses its cameras for seeing, since the wall was camouflaged as the surroundings, the tesla had no idea it was a wall and not a continuous road. This is where LiDAR becomes important as it doesn't depend on visuals but gives a accurate reading of distance.

Now that the car knows whats around it, it needs to know where it itself is. Thats where the next step comes in-

### Localisation
