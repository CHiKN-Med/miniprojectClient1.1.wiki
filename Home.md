# MED2 AAU CPH Miniproject Group 301
## 1) Introduction:
The goal of the Miniproject was to create a server client application which could run 3 or more clients. For this implementation, a quiz game was created with the visual library JavaFX to display the application and TCP for the server client connection.

Throughout this Wiki, several UML diagrams will be displayed in each of its own section, to display system behaviour, system structure, and interactions between different operations.  

## 2) Planning:
During the early phase of the project, the group brainstormed various ideas for the game. The group chose to go with the quiz idea and started making initial UML diagrams to get an overview of the logic for the project (See the Initial UML page). Once the diagrams were finished, the group discussed the topics they think they would need in order to create the project. Lastly, the group delegated work with the use of a SCRUM, which will was the framework used for the entirety of the project. Do note, during the first sprint some of the topics such as network could not worked on, as the topic was not introduced until the fourth lecture.

## 3) Implementation:
For the implementation, the application was written in the OOP language Java, while the windows loaded using FXML supplied by the JavaFX library. In order to design the windows with JavaFX, a Scene Builder was utilized. To control the elements in the FXML file, a controller is used. In order to initialize the controller the interface Intitilalizable was implemented as seen below:

![](https://github.com/CHiKN-Med/miniprojectClient1.1/blob/main/diagrams/codeSnippet1HomeWiki.png?raw=true)

The JavaFX elements from the FXML file are controlled in the controller class code. The IDE indicates the JavaFX element with a logo(see left of the Anchorpane in the image above). 

For the communication between the Server and the clients TCP is used. The communication is described in the ‘communication protocol’ section of the wiki.

As mentioned in “communication protocol”, the Thread class was used in order to handle multiple clients on the server. Each client has its own Thread object in UserThread.java, with its own DataInputStream and DataOutputStream connected to the server’s socket, which then is assigned to an ArrayList in Server.java. This is done in order to read and write to all clients individually. Thereby the Server implements multithreading by controlling multiple UserThreads (one for each client). 

![](https://github.com/CHiKN-Med/miniprojectClient1.1/blob/main/diagrams/codeSnippet2HomeWiki.png?raw=true)

The quiz class consists of three arrays, one String array with all the questions, one String array with all the corresponding options, and one int array with the number of the right answer. In order to send the questions to the Clients, the sendQuestion() method is used. sendQuestion takes in a questionNumber and then uses the sendMessage() function in order to send questions and answers. After the client has chosen an answer, the correctAnswers is replied. The sendQuestion() is then used in the showQuestion() method which uses a for-loop to go through all the questions, and afterwards set the user as ‘done’.  

![](https://github.com/CHiKN-Med/miniprojectClient1.1/blob/main/diagrams/codeSnippet3HomeWiki.png?raw=true)

![](https://github.com/CHiKN-Med/miniprojectClient1.1/blob/main/diagrams/codeSnippet4HomeWiki.png?raw=true)

For further development some bugs should be fixed. These bugs can be found in the Use Case description in the github wiki. 


