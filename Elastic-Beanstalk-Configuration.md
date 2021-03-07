# Setting up Elastic Beanstalk

## Creating new environment
* Click _**Create a new environment**_
     * Select environment tier
          * Choose _**web server environment**_
     * Create environment
          * Application name
               * Name whatever you would like, for the example app Jarvis, I would choose jarvis-production
          * Environment information
               * Leave default
          * Platform
               * Platform - Docker
               * Platform branch - Multi-container Docker running on 64 bit Amazon Linux
               * Platform version- leave at default
          * Application code
               * Sample application - Leave at sample application
          * Now click configure more options
               * This will open up a configuration page to configure to our specifications
* Configuring Elastic Beanstalk environment after creation
     * Software
          * Under _**Instance log streaming to CloudWatch Logs**_ click _**Enabled**_
![](https://github.com/RyanShahidi/Django-Nuxt-Docker-AWS-Cookiecutter/blob/main/wiki_images/eb_1.png)
          * Under _**Environment properties**_ add your environmental variables. You do not need to add RDS variables at this time.
          * Finally, click _**Apply**_
     * Load Balancing
          * Click _**Capacity**_
          * Under _**Environment type**_ select _**Load balanced**_
               * Min - 1
               * Max - 4
               * Leave rest as default and click _**Save**_
          * Now you should be able to edit the _**Load balance**_ tab.
               * Make sure _**Application Load Balancer**_ is selected
               * Under _**Listeners **_click _**Add listener**_
                    * Listener port - 443
                    * Listener protocol - HTTPS
                    * SSL certificate - SSL Certificate that you created previously
                    * SSL policy - ELBSecurityPolicy-TLS-1-2-2017-01
                    * Leave default process as default
                    * Click _**Add**_
          * Click _**Save**_

     * Network
          * There will be an “error” saying that this environment is not part of a VPC. Click _**Edit**_
               * Select the VPC configuration (todo - document this step)
          * Load balancer settings
               * Just select the first two availability zones for now, can expand in the future
                    * Ex: us-east-1a and us-east-1b
               * Select same zones for Instance settings
     * Database
          * Engine - postgres
          * Engine version - 12.2
          * Instance class - Leave as micro
          * Storage - Leave as 5
          * Username - Whatever you want (ex: jarvisuser)
          * Password - Whatever you want
* Click _**Create New Environment**_ to set-up the environment
