## Build
Created mySQL database and designed all required tables.
Developed our backend with Java, using Maven project and Jersey Rest services.
Connected the web app and Android app to CircleCi and Phabricator to be able to perform integration test and code reviews.
OMDB Api is going to populate the movie table with all user's favorite movies.

## Deploy
Created and deployed mySQL server on AWS RDS. Imported the database into the AWS RDS and made needed revisions and added some test data to the database.
Created a Tomcat 8 server on AWS and deployed the web app.

## API

Requests are sent to our MySQL database through elastic beanstalk. From an android application, inside of a class extending AsyncTask, the following code can be run to add a new user to the database:

            @Override
        protected String doInBackground(String... urls) {
            try {
                UserL2C newUser = new UserL2C(db.getUser(user_id).getfName(),
                                                db.getUser(user_id).getlName(),
                                                    user_id, db.getUser(user_id).getUserAbout(),
                                                        db.getUser(user_id).getUserDOB(),
                                                            db.getUser(user_id).getUserEmail(), db.getUser(user_id).getUserGender(), db.getUser(user_id).getUserLocation());


                Gson gson = new Gson();
                String json = gson.toJson(newUser);

                okhttp3.RequestBody body = okhttp3.RequestBody.create(JSON, json);

                okhttp3.Request request = new okhttp3.Request.Builder()
                        .url("[address to Add User Page]")
                        .post(body)
                        .build();

                okhttp3.Response response = client.newCall(request).execute();
                return response.toString();



            } catch (Exception e) {
                this.exception = e;
                return null;
            }
        }