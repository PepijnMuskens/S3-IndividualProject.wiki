I started to try and automate the release of my backend. My project builds into a docker container and I am trying to upload it to a Microsoft Azure service but the automatic part of this pipeline is not working yet. I can manually push publish it to the server from visual studio but I still get errors in github.

For the backend of the group project we made 2 backends witch are deployed on a azure server. to make sure every group member could publish their changes I implemented an automated deploy on the main branches of these projects. I had tried this before on my own project and got some errors but after a bit of debugging I got it working and fixed the issue in my own project as well.
![image](https://user-images.githubusercontent.com/79635315/174670529-b07f8175-5e63-4195-9d23-1ae0b68bc44c.png)

To make sure only working code was sent to the master branch i desided to work with a feature branch system. This way I could make a new feature but if it broke something in my overal code i could easily go back to the last version on the main branch.

![image](https://user-images.githubusercontent.com/79635315/174740633-eb1c4c93-2975-410a-9934-b1db849bef2e.png)

At the end of the semester i used up all my credits for azure and realised i was getting to dependend on azure. Our group project didn't have any data anymore and I could only run my own project localy. To solve this I added docker to my project so I could build docker images and upload them to dockerhub. This way someone else in my group could pull the docker image from dockerhub and publish it. 

![image](https://user-images.githubusercontent.com/79635315/174097046-fa929b6a-9d12-4eb8-99f2-3df058ad8125.png)
