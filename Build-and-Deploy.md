## How is it deployed?
CampusShare application is built and deployed on AWS Amplify. AWS Amplify connects to the GitHub master branch of the application and builds and deploys it. AWS Amplify also connects to AWS Route 53 to connect to the domain name that was bought for the CampusShare application. After it is connected to the master branch, it builds the application based on the pre-configured instructions (npm run build, in this case) and then deploys and verifies the deployment. Once these stages pass the test, the application is deployed and ready, as illustrated below. 
![CampusShare AWS Amplify ](https://bn1303files.storage.live.com/y4m163v5Fi3OidQGqmGFVuu2fVUyMusrKaY0miNVeLEF5FLJx-X5tbGTI3HRudLBNC2XEh5iMsCVJTOPmiv3vvQ7NmFBZpF3_5pfqtkgPYgJDTDfL_mgKlPcyyLA1aABDF3iVHmDGsMFADqibn4ytHpEUGf7xO4dSjUfgw0Pl0XLCmpoyjh9_UcOecF7nvxhsp9hWT0i9yp2Fujwtrb9ugqtA/aws-amplify.png?psid=1&width=1232&height=396)

AWS Amplify also auto-deploys the application upon any merge to the master branch, as illustrated above.
 
## More on AWS Amplify

AWS Amplify has a lot of capabilities, some which that CampusShare developers have used are:
* It is automatically HTTP-secured and renewed by AWS Amplify.
* It is used to test deploy any development branch of the repository before merging it to master.
* When submitting a pull request, the AWS Amplify runs a test to check if it will build and deploy successfully before merging to master. The notification is also linked to the Slack channel of the developers.
* It stores all environment variables of the application and can be invoked by process.env.THE_SECRET_KEY.