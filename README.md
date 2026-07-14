# used_car_price_prediction_model
this model is developed to predict the price of used cars.


log_1 13 june 2026

the given dataset has many missing values for the price given as "ask for price"
we took the feature price as output variable and all other features such as brand, model name, year of manufacturing, fuel type and kms driven as input variables

the data must be preprocessed as the names for brand and model must be assigned an numerical value so it can be used as as  feature

the feature names are converted to lowercase for ease of manupulation
removing bad values like "ask for values"
also need to remove the commas between numbers
the km_driven set was not clean and had few random values like petrol so we drop those values
there are 2 values of fuel type LPG which is very less for the dataset therefore we drop it

all the data types are string need to convert them to numerical value

also its better to use the feature as how old the car is rather than manufacturing year, so we do years used = (2026 - manufacturing year)

there are 48 different car brand and 525 different car names for using car names as a feature the model will become messy so we drop it and only use car brand as a feature by encoding it

we are done with data cleaning, feature engineering and encoding

last_log 
studied about it and found out that the data set is very small, causing the issue for car names like they appear less than 10 times for each one and droping it wont solve the problem either as it is an important factor therefore this model can't be trained very well.