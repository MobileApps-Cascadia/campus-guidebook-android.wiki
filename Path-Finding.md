## Summary
Our initial plan for implementation was to have GPS and use Google Maps for navigation. When looking into this, I identified many downsides and challenges to overcome. First off, civilian GPS is only accurate to within 10 feet making precise navigation on foot difficult and unreliable. Second, GPS does not determine height natively making navigation in buildings hard as there is no indication of which floor the user is on. Because of this, I decided to create a new method of navigation inspired by games like “The Oregon Trail” (wayfinding). I identified significant landmarks for navigation in a portion of the campus and added them as locations with directions to other accessible locations. I then created a proof-of-concept algorithm that advanced to the next destinations in search of the desired ending destination. I would log the path taken and display it as steps. The idea is that the user will have a step-by-step guide on how to get to the destination that is expandable and adaptable. This also mitigates the need for accurate GPS tracking.

##Data Map (Save svg and zoom if needed):
![Lucidchart Data Map](https://github.com/MobileApps-Cascadia/campus-guidebook-android/assets/77463529/61333308-dc66-4ede-ba9a-59d40df4d95a)
##Figma Export:
[campus guidebook (1).pdf](https://github.com/MobileApps-Cascadia/campus-guidebook-android/files/13643471/campus.guidebook.1.pdf)

##TODO:
1. The current way to access the pathfinding is to use the ARK page of the home page. This will navigate and generate a path for a hard-coded destination.
     a. Move the pathfinding to after an event's details. The user should click on the event's location and get navigation steps to the destination.
2. Implement a Graph data structure and implement Dijkstra's algorithm for accurate and consistent shortest path finding.
     a. Here are some good articles to assist with this:
          - https://favtutor.com/blogs/dijkstra-algorithm-java
          - https://www.geeksforgeeks.org/implementing-generic-graph-in-java/#
