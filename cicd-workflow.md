# Continuous Integration Continuous Deployment Workflow


## Latency workflow based on Gitlab 

  Latency's workflow is described by the image below:

  ![CI-CD](https://github.com/latency-ayla/wiki/blob/master/images/CI-CD.jpg)

  It is characterized by the following key ideas:


  1. It is very important to write unit tests for every feature that is developed in the 
    local area. All code pushed on to master needs to be tested as possible so that we don't 
    pollute the master branch with bugs.


  2. It is important to use the code revision phase to involve other programmers to see and comment the code. It only needs that the programmer pushes its development branch and creates a merge request without assignee and uses dhe prefix WIP in the title of the MR. It can use @cc and the names of the programmers that will recieve a notification to review the code.

  3. Master branch is associsted with our staging environment and the code in the repo will be deployed automatically running the CD scripts. There will not be any manual intervention in this process.

  4. Once the code in master is deployed in the staging environment all integration tests will be run and we will get a report with the results, any fail tests will have to be dealt with by opening issues to get them solved.

  5. If all tests pass successfully it will be possible to merge the last master commit in the pre-production branch.

  6. Pre-production branch is associated to our system environment and it will be as close as the production environment as possible. This environment is appropriate to run end-to-end tests, customer experience tests and stress tests. The code will be deployed on the pre-production environment automatically by executing CD scripts.

  7. If all tests pass successfully it will be possible to merge the last pre-production commit in the production branch

  8. Production environment is associated to the production environment. The code will be deployed on the production environment automatically by executing CD scripts.