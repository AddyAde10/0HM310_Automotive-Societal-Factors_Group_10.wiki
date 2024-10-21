Welcome to the wiki page of Group 10 of the course 0HM310 Automotive Societal Factors!

Here, we will post one or more updates per week to update you on our progress. An overview of our project can be found in the _project overview_ page.

## Week 1:
### Friday 6 September:
During the first tutorial, we met for the first time. We agreed that our task for the next meeting (tuesday 10/09) was to install _Unity_ and get the _Coupled Sim_ working on each of our laptops.

## Week 2:
### Tuesday 10 September:
After the second lecture, we had our first actual group meeting. Laurens & Daan are quite new to GitHub, so Aditya gave a quick explanation. After that, we were able to finalize the installation of the _Coupled Sim_. It now works for all of us. Moreover, during the meeting we discussed some general ideas for the project. At the moment, we plan on working on _Use Case 1_, called '_Interstate Pilot Using Driver for Extended Availability_'. We came up with the following ideas:
1. The VR simulation/experience starts in human driver mode. Ones the vehicle has entered the highway, the driving task is safely handed over to the driving robot. When the vehicle approaches the exit, the driving task is returned to the human driver. This situation requires the following:
   * There must be a way to switch between driving modes (called _roles_ in the _Coupled Sim_).
   * There must be some kind of navigation (either specified by the user of the simulation, or a 'hardcoded' route from a particular highway entry to a particular exit).
2. The VR simulation/experience starts in autonomous mode. This does not require the need of mode switching, but might not allow us to showcase the theories and principals covered throughout the course.

We plan on discussing this with the course supervisors during the upcoming tutorial.

### Friday 13 September:
During this tutorial we came up with the simulation/experience that we want to create for the project:
* While driving on the highway, there will be some kind of obstruction (either an accident or road work). Therefore, the _Highway Administration_ has closed one or multiple lane(s). This results in a scenario, where both autonomous and human-operated vehicles must merge to the remaining lane(s).
* The lane closure will be indicated by electronic matrix signs above each lane mounted on a 'bridge'. This requires us to create such a matrix bridge in Unity as a 'component'.
* As discussed in todays tutorial with Pavlo, the information from the matrix bridge will have to be 'read' by creating a script that is able to fetch information of a specific component based on the position of the component (to make sure that first the information of the first matrix bridge is read, followed by the information of the next matrix bridge, etc.).
* The autonomous cars must be able to use the matrix information to smoothly merge to the open lane(s). The solution might involve some kind of cooperative driving between the autonomous cars.

There was relatively limited time ask questions to Pavlo, so the question about switching between manual operation and autonomous driving remains unanswered. We noticed that we must first understand _Unity_ and the _Coupled Sim_ better, before we are able to start actual work on the scenario. The upcoming week we will focus on this.

## Week 3:
### Tuesday 17 September:
We started this meeting with discussing what we discovered about the  _Coupled Sim_. Aditya seemed to have the best understanding and explained some final things to Laurens and Daan. The group continued by making the following sketch as guidelines for the project:

![Screenshot 2024-09-22 115612](https://github.com/user-attachments/assets/fb20e6ed-3949-4a70-b9da-27ffe90913b2)

Now that we have a bit better understanding of the _Coupled Sim_ and how to proceed with the project, we feel ready to start working on implemanting the scenario in the simulator. We defided the work for this week into three seperate tasks:
1. Create waypoints along the path shown in the image -> Aditya.
2. Add _Ego_ cars (NPC's) along the path -> Daan.
3. Update the start scene to make the simulator start at the position indicated in the image - Laurens.

### Friday 20 September:
Daan was sick today, so he was not able to attend the tutorial. Luckily, Aditya and Laurens were present and continued with their work on the project. Laurens' Unity suddenly did not work anymore. During the tutorial he did not find a solution ,so he needs to reinstall everything for next week.

## Week 4:
### Tuesday 24 September:
After today's lecture, we continued working on the tasks from last week. During the weekend, Aditya managed to change the path of the autonomous car to drive on the highway from the startpoint to halfway across the highway. However, the driven path is not so smooth, as the vehicle drives in straight lines from waypoint to waypoint. Although this is a simple fix, it will be quite time consuming, as he will just add more waypoint along the path.

Seperately, Laurens managed to get the scene to start at the desired location and then continued to help with Daan's task.

Daan tried to spawn NPC cars in to the simulator. He took the work from Pavlo's _trust_ repository as example, but did not manage to get it to work. Since there will not be a tutorial this week due to Momentum, he decided not to wait for the tutorial of next week and sent Pavlo an email to ask for help. He shared a different repository with an example of a driving NPC car. Today, with some help from Laurens, Daan managed to spawn a car in the sim and make it do a lap around the highway. Similarly to Aditya's problem, this lap is not smooth, so it will require more waypoints.

Whilst brainstorming about the project today, we noticed that we still sometimes think of the project as a programming task and struggle to keep it a project that focusses on creating an experience/simulation. Therefore we find it a bit difficult to judge if our project is difficult enough or if we should add more to the project. We have some ideas for that, which are described in the project overview page. We will ask about this during next weeks tutorial and for now continue working on the tasks described above. 

## Week 5:
### Tuesday 1 October:
In the weekend, the issues with the smoothness of the trajectory were solved by adding more waypoints. Although this was a simple task, it took quite some time as each waypoint had to be adjusted by trail-and-error. Besides, we couldn't make much more progress, as we struggled with how to continue our project whilst keeping in mind human centred design and could not ask Pavlo for help as there was no tutorial last week and next Friday. We did agree that we need some kind of method to test how people experience the simulation and plan to use a time/distance measurement to determine when people feel unsafe in the simulation.

### Friday 4 October:
As some of the group members could not meet on Friday and there was no tutorial, we decided to continue working on our own. Laurens worked on working out the project in more detail (see _Project Overview_). We believed this was necessary to get a better idea of how to proceed with implementing human centred design.

## Week 6:
### Tuesday 8 October:
As there was no lecture in class and people were again busy with other projects, we did not meet in person. Aditya will be trying to understand how to implement a time/distance measurement, Daan will work on the matrix signs and Laurens will continue brainstorming.

### Friday 11 October:
Today we finally had the opportunity to ask questions again to Pavlo. He explained that it would be sufficient to show one simulation experience, and not for example a big test similar to he has shown in his tutorial slides. We can apply human centred design by e.g. looking at previous research and common sense. Therefore, we came up with the idea to start with HMI that visually shows a warning to the user of the experience that the merging will start. This is explained in more detail in the _Project Overview_ page.

Practically, the matrix signs are as good as finished. This allows us to finish the "environment" of the simulation and define the final path of all the cars. Laurens made good progress on implementing a time measurement and got some helpful suggestions from Pavlo. Daan will finish the matrix signs and the vehicle paths. Aditya started working on understanding the HMI's. 

## Week 7:
### Tuesday 15 October:
As the teacher was ill today, there was no lecture and no tuturial. Aditya continued on implementing eHMI displays on the car. Daan finished the bridges with matrix boards and only has to place them on the right positions. Laurens almost finished the timer and is also looking into how to stop the timer by pressing a button. 

### Friday 18 October:
Today was a very good day since we made a lot of progress. Aditya finished the eHMI boards on the car and added the messages that the eHMI's had to show. The three eHMI's were placed on the front of the car, on the back of the car and on in the inside of the car for the passengers. He only could not change the message on the eHMI yet by clicking a button. This was asked to Pavlo on how to do this and was done and completed later this tutorial. Aditya also added multiple camera views of the car that the person doing the experiment is in. Now there are three points of view. One from the driver point of view, one from the passenger point of view, and one from above that you see the entire car and road. Daan finished positioning the bridges with matrix boards and also placed cars on the middle of the highway to indicate an accident. With this, the entire surroundings, except for the cars driving on the highway, is done. Daan helped Laurens finishing the timer during this tutorial. Laurens was able to implement the timer with a button to stop it before this tutorial. The time was also shown on the screen. However, after discussion we came to the conclusion that we did not want to have the time on screen and that we wanted to stop the time by pressing a button. During this lecture Laurens with the help of Daan looked into this and were able to do this. Now we are able to conduct the actual experiment and keep track of how long it takes before people start feeling unsafe. This is namely the moment that the person doing the experiment has to push the button to stop the timer.

With all of these things ready it was time to put everything together. Aditya left a little early since he had already done so much. Laurens and Daan then put the branch with the eHMI's, the branch with the timer and the branch with the bridges with matrix boards all together in one branch. Putting this all together showed us how far we actually were with the project. Meaning that we were almost done. What is left is to add more NPC cars driving on the highway and then to do the finishing touches. This is for this weekend and for next week.