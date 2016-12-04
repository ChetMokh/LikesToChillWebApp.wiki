## Build
Created mySQL database and designed all required tables.
Developed our backend with Java, using Maven project and Jersey Rest services.
Connected the web app and Android app to CircleCi and Phabricator to be able to perform integration test and code reviews.
OMDB Api is going to populate the movie table with all user's favorite movies.

## Deploy
Created and deployed mySQL server on AWS RDS. Imported the database into the AWS RDS and made needed revisions and added some test data to the database.
Created a Tomcat 8 server on AWS and deployed the web app. Web app is not completely done but it is live and we update it once we have code reviews and tests ready.

## OMDB API
requests from OMDB are all sent to http://www.omdbapi.com/? without the use of a key. Searching for a movie like Frozen by title would be called using http://www.omdbapi.com/?t=frozen&y=&plot=short&r=json to return json data. Some sample code used to return movie data and parse into java objects:

        String url = "http://www.omdbapi.com/?t=" + editTextMovieName.getText().toString() + "&type=movie&y=&plot=short&r=json";
        new JsonTask().execute(url);

        private class JsonTask extends AsyncTask<String, String, String> {
        protected void onPreExecute() {

            super.onPreExecute();

            pd = new ProgressDialog(SearchForMovies.this);
            pd.setMessage("Please wait");
            pd.setCancelable(false);
            pd.show();
        }

        protected String doInBackground(String... params) {

            HttpURLConnection connection = null;
            BufferedReader reader = null;

            try {
                URL url = new URL(params[0]);
                connection = (HttpURLConnection) url.openConnection();
                connection.connect();

                InputStream stream = connection.getInputStream();
                reader = new BufferedReader(new InputStreamReader(stream));
                StringBuffer buffer = new StringBuffer();
                String line = "";

                while ((line = reader.readLine()) != null) {
                    buffer.append(line+"\n");
                    Log.d("Response: ", "> " + line);
                }

                return buffer.toString();

            } catch (MalformedURLException e) {
                e.printStackTrace();
            } catch (IOException e) {
                e.printStackTrace();
            } finally {
                if (connection != null) {
                    connection.disconnect();
                }
                try {
                    if (reader != null) {
                        reader.close();
                    }
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
            return null;
        }

        @Override
        protected void onPostExecute(String jsonResult) {
            super.onPostExecute(jsonResult);
            if (pd.isShowing()){
                pd.dismiss();
            }

            try {
                JSONObject jObject = new JSONObject(jsonResult);
                title = jObject.getString("Title");
                year = jObject.getString("Year");
                plot = jObject.getString("Plot");
            } catch (JSONException e) {
                e.printStackTrace();
            }

            textViewOmdbResponse.setText(Html.fromHtml("<b>" + "Title: " + "</b>" + title + "<p><b>"
                    + "Year: " + "</b>" + year + "<p><b>" + "Plot: " + "</b>" + plot));

            new getIfExists(user_id,title).execute();

        }
    }