Welcome to the wiki page of Group 10 of the course 0HM310 Automotive Societal Factors!

Here, we will post an overview of our project. More detailed progress updates and decisions can be found in the _project update_ page.

### Project overview:
* **Use Case:** _Interstate Pilot Using Driver for Extended Availability_
* **Scenario:** While driving on the highway, there will be some kind of obstruction (either an accident or road work). Therefore, the _Highway Administration_ has closed one or multiple lanes. This results in a scenario where both autonomous and human-operated vehicles must merge to the remaining lane(s).

### Possible ideas/expansions to better align with topics discussed in the lectures:
* The middle to lanes of the highway function as dynamic lanes to use during heavy traffic. The car needs to merge onto this lane when it notices it is busy.
* Have one lane of the highway only available to autonomous cars. The vehicle needs to detect that it can make use of this lane and merge onto it.
* Implement a failure scenario where the vehicle does not merge when the matrix signs instruct it to do so. The vehicle is about to run into the construction work ahead. By pressing a button, the user of the sim can indicate his awareness to notice the issue and take over control.

### Elaboration on the chosen topic
After further evaluating the above mentioned possible ideas we had chosen one to further work out. This was the idea of a car merging into one lane due to construction work or an accident ahead. This merging will be indicated by matrix boards above the road. The first one will tell the speed limit, which will be slower than the maximum speed limit, the second one will tell an even lower speed and the final matrix will show a red cross indicating that the lane is not allowed to drive on.
When this project was worked out, we felt that there was still something missing. Namely, the measuring of a human response or feeling. This is also where the lectures are mainly about and also comes back in the examples of the tutorials. So we decided to include a measurment in our project where a feeling of human safety or preference can be measured.
The test we are going to conduct is: when the passenger of the AV wants to merge. This means a person will set behind the laptop where the AV will drive on the highway and will slowly encouter the first matrix board. Of course we will not tell that this matrix board is here or what is happening further on on the highway. We will only tell the person behind the laptop to press a key when he or she feels like the AV has to merge to one specific lane. Analyzing if the person notices the matrix board and is paying attention is one, but we will also keep track of the time and distance it takes for the person to press the key to make the car merge. When does the passenger not feel safe anymore on the "closed" lane? Conducting multiple experiments we will hope to get a better understanding of safety on the highway while also testing situational awareness on the highway.