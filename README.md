
**Note**: Run all commands from the base directory of the project for this assignment.

## Task

Your assignment is to create a pipeline and update the web application to add temperature data to the prediction model.

### 1. Examine original code

Start by examining the starter code to understand the pipeline in its original state. Then look at web/web.py to see how the form is defined. Note that the form fields are defined in the class "FeatureForm" and the property names in that class match the feature names in the prediction model.

### 2. Create combine_temp.py
Now create a new step in the pipeline by adding a script to the "scripts" directory, this new script should be named "combine_temp.py". It must take three arguments on the command line:

  - trips_without_temp_clean
  - temp_by_date
  - trips_with_all_weather

It will be called with this command:

  ```
  python3 scripts/combine_temp.py \
    data/trips_without_temp_clean.csv \
    data/temp_by_date.csv \
    data/trips_with_all_weather.csv
  ```

The script will take join the first two files based on date, then write the trips_with_all_weather file. This file will be very similar to the trips_without_temp_clean file, the only difference is that it will include the temp_min and temp_max columns.

### 3. Update train_trip_duration_predictor.py

Update the train_trip_duration_predictor.py script to use the new features in the trips_with_all_weather file. Adding these features should improve the model's accuracy.

### 4. Create a pipeline

After combine_temp.py is working, create a pipeline using a method of your choice.

This pipeline should use combine_temp.py to create trips_with_all_weather.csv, then use train_trip_duration_predictor.py to create trip_duration_predictor.pkl.

Create a file named `run.sh`. Put the command(s) to execute your pipeline in this shell script. The grader will run `bash run.sh`.

### 4. Add the temperature fields to the web application

With the new model in place, the web app will start giving you an error because the number of features that the application is trying to predict with no longer matches the number of features in the model.

Update the application to add the new fields. This should just be a matter of adding **temp_min** and **temp_max** properties to the FeatureForm class. (The new fields will look very similar to the mean_wind and inches_precip fields.)

You can start the web app with this command:

  - `python web/web.py`

In the Vocareum environment you can access the running application by clicking the **port:3000** link in the upper left corner of the Vocareum interface.
