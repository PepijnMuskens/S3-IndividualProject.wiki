During the semester I worked to little with testing. Every time I made a new feature I tested it out for myself and thought wat could go wrong and fixed a few issues. But when I implemented the new feature in the whole project I would usually find a new bug and have to make more changes. Nearing the end of the semester I tried to make a method to detect when their was a Bingo in a 2 dimensional array. To avoid having to go true my whole application and adding fake data to simulate a bingo I started with writing the tests to confirm all possible Bingos were being detected. This saved me some time in the end because I had to go back a few times to make some changes but thanks to the tests I knew which kind of bingo's were not recognized.
![image](https://user-images.githubusercontent.com/79635315/172865630-93c1ba2a-8ba4-4f2f-aa55-04a9b957fed4.png)

To test the frontend of my project I started using Cypress. it can run e2e tests to test my whole application and was not too complicated to set up. It visits a page on your site and can search for contend or test responses from other actions. It even saves snapshots from you site in different states so you can see things you wouldn't see if you would test manually like what the page looks like before a request gets a response back. 

![image](https://user-images.githubusercontent.com/79635315/174083381-3fc559a0-db3e-4a13-bfd9-0794fe55f8a1.png)

I wanted to implement this in my pipeline so I could test it every time a new change was committed to Git but my deployed server for my backend used all my credits so I wasn't able to test without running backend locally.

To check if the quality of my code was acceptable I used SonarQube. I Added all my backend projects and got mostly positive results. The project with the most issues was SteamBingoGame, I was already expecting this since it still had a lot of bug in it. I decided to try and improve every project at least a bit.

![image](https://user-images.githubusercontent.com/79635315/174779534-262c654f-9d71-4fef-a6c1-af0d98cb51d5.png)

For the api gateway it was mostly a few lines of unused code which I used during testing. In my brand service most of my issues were making variables readonly were possible. this was mostly the same in my productservice and the bingocreator with some feedback on adding '{' on if statements. The steam game service took the most work and had the most issues. Still most of the issues were the same as before with here and there a few new once. All and all I was happy to get all my projects an A as rating.

![image](https://user-images.githubusercontent.com/79635315/174844493-38976b2b-cddb-457a-ae45-c944ad4f001c.png)

To test the quality of the frontend of my application I used sonarcloud. I was positively surprised by the results of the scans but still wanted to try and improve on them below are the before and after results. I managed to solve every issue the scan found for my project.
![image](https://user-images.githubusercontent.com/79635315/174844128-e5f169bc-dfac-4e15-b6f3-d1611c325bae.png)
![image](https://user-images.githubusercontent.com/79635315/174848722-e7e1589a-58f4-475b-b8d9-ee93632166e5.png)


 
SonarQube https://app.codacy.com/organizations/gh/PepijnMuskens/repositories
SonarCloud https://sonarcloud.io/projects