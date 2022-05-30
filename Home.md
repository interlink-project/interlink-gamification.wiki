This project introduces a “serious game” for the INTERKIN collaboration environment. The goal of this is to strengthen the collaboration between the team members, measure their engagement, and represent their level of expertise across different dimensions (e.g., management, development, communication, etc.). A project succeeds when the management, the development/deployment and the exploitation dimensions are adequately covered. 

Based on this consideration, the game we have in mind tracks the team members' relevant actions and assigns them the three different kinds of points: management, deployment and exploitation. Specific levels and leaderboards in the dimensions of the different points measure the contribution of a single player to the project. This could be important when the project owner will distribute the shares and, in general, it is a way to recognise each single-player contribution. 

Finally, the idea is to introduce challenges in order to introduce prioritization in the project task execution. As an example, if the project owner requires a task completed in a short time he/she can insert a challenge that doubles the deployment points to the player who will complete it in time. The game is based on relevant action tracking: open a forum discussion, organize a meeting, manage/contribute to a deliverable, etc. This could be a tricky point since it is not so easy to understand when a specific action or a task is completed. In order to handle this in this first release, the points assignment is based on a task/subtask complition.

The gamification is introduced in Interlink via  Interlink Gamification Engine. 

# Architecture
The solution is based on FBK Gamification Engine which is extended in order to fulfil the Interlink requirements and constraints. In Interlink a Game is based on the Interlink Process Structure. The game is configured with a standard distribution point table with associates each task with the set of points (management, development, exploitation). The project owner can at any time change the game configuration at the level of the process/service tree. 

In particular, he/her can: 
- modify the number of points for a specific task 
- modify the thresholds points required to gain the different levels
- add challenges

# Getting started

The project is based on: 
- JDK 11
- MongoDB 
- Spring Boot 

## Configuration
You can set the following configuration parameter in [application.yml](src/main/resources/application.yml)

## Games and templates configuration
In order to link a Interlink Process to a Game you have to create a template file which maps the Interlink Process Task to the points. In the following file a configuration example. 

[Template](example/template.json)

The environment supports different games. The game must be defined using FBK Gamification Engine Language. The following are the specification of the game default game.

[Game](example/game_1.json)

You have to copy and put both those files in <your_import_folder>

# Security

To be implemented

# Start up

In order to start Interlink Gamification Engine, it is required to run the following command from the project root(profile specific).

- Clone the project with `git clone <gitpath>`
- Compile the project with `./mvnw clean install`
- Start your MongoDB
- Lanch the server with java -DstatsLoggerLevel=INFO -Dimport.dir=<your_import_folder> -jar target/gamification-<version>.jar --spring.profiles.active=no-sec

Here you can reach the Interlink Gamification [swagger](http://localhost:8080/swagger-ui.html)

# Use example

- refresh the template 
`curl -X GET "http://localhost:8080/interlink/gametemplate/refresh" -H "accept: */*"`

- get the template associate to a process type filtering it via tags
`curl -X GET "http://localhost:8080/interlink/gametemplate/process1/list" -H "accept: */*"`

- instantiate the game based on the template filtered
`curl -X POST "http://localhost:8080/interlink/game/processId/my_process_id" -H "accept: */*" -H "Content-Type: application/json" -d "{\"id\":\"6284bc923b18c875d7d808a3\",\"name\":\"game_one\",\"processId\":null,\"tagList\":[\"process1\",\"process3\"],\"taskList\":[{\"id\":\"one\",\"management\":100,\"development\":30,\"exploitation\":100,\"completed\":false,\"subtaskList\":[],\"players\":[]},{\"id\":\"two\",\"management\":40,\"development\":100,\"exploitation\":40,\"completed\":false,\"subtaskList\":[],\"players\":[]},{\"id\":\"three\",\"management\":40,\"development\":100,\"exploitation\":40,\"completed\":false,\"subtaskList\":[],\"players\":[]}],\"active\":true,\"filename\":\"game_1.json\",\"description\":null}"`

- get the game definition by process id
`curl -X GET "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7" -H "accept: */*"`

- claim a task for player_one
`curl -X PUT "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/task/one/claim" -H "accept: */*" -H "Content-Type: application/json" -d "{\"id\":\"player_one\",\"name\":\"player_one\"}"`

- claim a task for player two
`curl -X PUT "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/task/one/claim" -H "accept: */*" -H "Content-Type: application/json" -d "{\"id\":\"player_two\",\"name\":\"player_two\"}"`

- get task status
`curl -X GET "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/task/one" -H "accept: */*"`

- update the task status assigning points to the players modifing the task payload
`curl -X PUT "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/task" -H "accept: */*" -H "Content-Type: application/json" -d "{\"id\":\"one\",\"management\":100,\"development\":30,\"exploitation\":100,\"completed\":false,\"subtaskList\":[],\"players\":[{\"id\":null,\"name\":\"player_one\",\"management\":100,\"development\":0,\"exploitation\":0},{\"id\":null,\"name\":\"player_two\",\"management\":0,\"development\":30,\"exploitation\":100}]}"`

- complete the task and assign points to the players
`curl -X PUT "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7`

- get game players
`curl -X GET "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/player" -H "accept: */*"`

- get player status
`curl -X GET "http://localhost:8080/interlink/game/6284bcea3b18c875d7d808a7/player/player_one" -H "accept: */*"`




