# Understanding the Web Application

The following elements interact with the App (C4 model representation):

![C4 Diagram Architecture](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/architecture-c4/Repository%20Analysis%20Architecture.png)

Below is the figure that represents the packages and relationships of the main application classes and components

![Diagrama de Classes e Pacotes](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/class%20diagram/class%20diagram.png)

Each application user can register one or several git repositories to be registered and analyzed. The application has a shared queue that receives all git repositories from all users of the application. As soon as the repository(s) are queued they are also saved in the data base with the registered status. Below is the figure that represents the flow of registration of git repositories by their users.

![Diagrama de Sequência do fluxo de cadastro de repositório(s)](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/sequence%20new%20repository/sequence%20new%20repository.png)

The application implements a consumer that analyzes the shared repository queue. If you have at least one repository queued, the consumer process removes the repository from the queue and performs cloning actions, analyzing commits and updating the status of the repository in the database as analyzed. There is also an auxiliary queue that stores the details of the analysis of each repository, so that a JSON file is then generated and saved in the file system. Below is the figure that represents the queue's repository consumption flow.

![Diagrama de Sequência do fluxo de análise de repositório(s](https://github.com/myplayareas/sysrepository/blob/master/docs/diagrams/out/sequence%20repository%20analysis/sequence%20repository%20analysis.png)