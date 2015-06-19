Welcome to the project-neev wiki!


# Milestone 0
This milestone of Project Neev aims to focus on building the foundation of the overall Platform. The key focus areas of Milestone 0 are as following -
1. Have a Continuous Integration and Deploy Pipeline for common Projects
2. Have a Workload Deployment manager that can schedule deployments across wide range of Infrastructure
3. Use commonly available Infrastructure options as the underlying layer of the Platform
4. Provide common Project templates that contain Boilerplate implementation of an application like grails create-app. This must provide some basic scaffolding and provide an easy way for developers to start the project
5. Have a Bakery that can be used to generate standardized Base images for all deployments
6. Allow Developers to be able to test their applications locally, and trigger CI and CD Pipeline.

The reason for selecting the above focus areas is to provide a ready to use first iteration of the Platform to Development teams. This will increase confidence, demonstrate the overall idea and also provide a basis to test the Platform with early Projects.

# Approach

To be able to accomplish this, and build system that can provide such functionalities, we took the following approach -
1. We setup a Docker Image Registry that will be privately used internally within the development teams.
2. We also setup a Jenkins CI Server in Master and Slave form that will become the orchestration agent of the build and deployment process.
3. We setup a Bakery Server that will be used to create standardized Docker Images for the Projects. For any project that uses this Platform, it needs to use these standardized Docker Images for deployment. 
4. The Bakery Server generates the standard Docker images that will form the basis of any project in the organization. For example:- A Simple Java web Application running behind Apache Tomcat that uses MySQL database, will require standardize base images for Tomcat Application server, and MySQL database. 
5. 
