# Understanding the Web Application

The following elements interact with the Web App (C4 model representation):

![C4 Diagram WebApp](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/architecture-c4/Repository%20Analysis%20Architecture.png)

Architecture view of SysRepoAnalysis

![Architecture view of SysRepoAnalysis](https://github.com/Technical-Debt-Large-Scale/sysrepoanalysis/blob/main/docs/Architecture%20View%20of%20SysRepoAnalysis.png)

**Web Flask App Server**. The SysRepoAnalysis is hosted on [Flask Server](https://flask.palletsprojects.com/en/2.1.x). The Flask server allows the SysRepoAnalysis tool to interact with Github repositories, Database server, FileServer and Message Broker Server. There are four components in Flaks Server: _View components_ to manage I/O forms, _Controller components_ to control interactions among users interactions requests with application, fire actions over repositories under analysis, interaction with database via _DataAccess component_ and _Analysis Repository component_ that is responsible to registry the Producers, Consumers, actions and Message Broker Server. 

**Message Broker Server** that is an intermediary module that translates a message from the messaging sender (producers) to the messaging receiver (consumers) using queues to control the actions requests over repositories. It is running over [RabbitMQ](https://www.rabbitmq.com) because it can be deployed in distributed configurations to meet high-scale, high-availability requirements and has easy integration with python applications. 

There is a Producer (P1) that starts the process of cloning the user repository. This producer is implemented in Web Flask App Server to facilitate the user web integration. This producer (P1) sends a message to queue (Q1) that is responsible for controlling the cloning repository requests. The Consumer C1 consumes the actions (messages) from the queue (Q1) and executes the cloning process of users repositories in File Server. The File Server is responsible for saving cloned repositories and file results generated from Web Flaks App Server and other consumers interacting with this web application. The Consumer C2 receives messages from queue (Q2) that is responsible for controlling the status actions of repositories and updating the status on Database. Consumer C3 receives messages from queue (Q3) that is responsible for controlling the requests about actions to analyze commits and modified files from repositories after that C3 saves file results analysis in File Server. Consumer C4 receives messages from queue (Q4) that is responsible for controlling the requests about actions to generate structured JSON files from repositories analysis after that C4 saves file results analysis in File Server.
Consumer C5 receives messages from queue (Q5) that is responsible for controlling the requests about actions to calculate software metrics from repositories analyzed, after that C5 saves file metrics results in File Server. Consumer C6 receives messages from queue (Q6) that is responsible for controlling the requests about actions to analyze critical files from repositories analyzed and generate scatter plots about that after that C6 saves reports results in File Server. Consumer C7 receives messages from queue (Q7) that is responsible for controlling the requests about actions to generate treemap and heatmap based on calculated metrics from repositories analyzed, after that C6 saves reports results in File Server.

Below is the figure that represents the packages and relationships of the main application classes and components

![Diagrama de Classes e Pacotes](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/class%20diagram/class%20diagram.png)

Each application user can register one or several git repositories to be registered and analyzed. The application has a shared queue that receives all git repositories from all users of the application. As soon as the repository(s) are queued they are also saved in the data base with the registered status. Below is the figure that represents the flow of registration of git repositories by their users.

![Diagrama de Sequência do fluxo de cadastro de repositório(s)](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/sequence%20new%20repository/sequence%20new%20repository.png)

The application implements a consumer that analyzes the shared repository queue. If you have at least one repository queued, the consumer process removes the repository from the queue and performs cloning actions, analyzing commits and updating the status of the repository in the database as analyzed. There is also an auxiliary queue that stores the details of the analysis of each repository, so that a JSON file is then generated and saved in the file system. Below is the figure that represents the queue's repository consumption flow.

![Diagrama de Sequência do fluxo de análise de repositório(s](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/sequence%20repository%20analysis/sequence%20repository%20analysis.png)