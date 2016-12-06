## Build
* Created mySQL database and designed all required tables.
* Developed our backend with Java, using Maven project and Jersey Rest services.
* Connected the web app and Android app to CircleCi and Phabricator to be able to perform integration test and code reviews.
* OMDB Api populates the movie table with all user's favorite movies.

## Deploy
* Created and deployed mySQL server on AWS RDS.
* Imported the database into the AWS RDS and made needed revisions and added some test data to the database.
* Database works perfectly and communicating with the webapp smoothly.
* Created a Tomcat 8 server on AWS and deployed the webapp.
* Using Circle Ci and AWS Elastic Bean Stalk created continuous deployment.
  * [Here is the link to AWS Webapp](http://lowcost-env.8jm8a7kdcg.us-west-2.elasticbeanstalk.com/)