# Setting up Route 53

## Choose _**Hosted Zones**_ on the left. Select the domain you are using. 
## Click _**Create Record Set**_
* Name - Domain name that you want to use to route traffic to your Elastic Beanstalk environment
* Type: A - IPv4 address
* Alias - Yes
* Alias target - the URL of the elastic beanstalk environment
* Routing Policy - Simple
* Evaluate Target Health - No
