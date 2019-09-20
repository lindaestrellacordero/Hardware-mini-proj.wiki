Welcome to the Hardware-mini-proj wiki!

Linda Cordero and Saranch Kowarthi 
Professor Pisano
Senior Design EC463
September 20, 2019
Hardware Mini-Project Report
In this project we were tasked with configuring a Raspberry Pi and creating an algorithm that would count the cars on the highway and therefore deduce the level of traffic congestion. We chose algorithms given to us through the <code> section of the github hardware project page. We chose these and did not look for others because we hoped it would be good enough to work. Since we are not experienced with Python we ran out of time and energy to find other codes or optimize the code without ruining it. 
Our initial system was to count the cars frame by frame and then compare it to the previous frame’s count. We did this from an overhead view. If the new count is larger, then we add the difference between the frames to the count; otherwise, the counter stays steady. However, this process completely neglects new cars, when cars leave and enter in the same frame, the count stays the same. We had about 80% accuracy with this algorithm. 
We thought of using a different system, where we count cars at a much slower rate and from a different view. The view was from the side of the highway, where one car can block the view of another car in another lane. We count the cars in one frame, try to wait enough time for all those cars to pass, and take another frame in which to count the cars again. It was difficult to find a perfect frame rate in which to count the cars. We either went to fast, causing us to have a lower count, or we went to slow, where cars were counted more than once. Compared to manual detection we were always above due to over counting. We had about 75% accuracy. We decided to continue with our original algorithm.


Figure 1: Live counter of the cars passing by and being detected on the raspberry pi.

Our system could be improved if we were able to detect a car and continue to detect it as the same car until it is off the screen. There are other fundamental flaws in the original algorithm: it double counts cars and it will sometimes identify phantom cars.  The double counting would occur when there is a secondary color on or near the car.  The algorithm draws a second circle, sometimes around a large distinctly colored bumper. Or it may interpret a similarly colored rear light of a nearby car as part of the car.  It will also identify parts of the road as a car; however was due improper video stability. To increase the accuracy of our second algorithm, lines could be drawn for the different lanes, and different lanes could be counted at different intervals to ensure less false counts. Overall, a cleaner, and more stable video would dramatically improve our result. 

Figure 2: Car Detection Graph captured from the pi     	


 
 
 
 
