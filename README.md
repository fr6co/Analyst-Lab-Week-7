Weather Data ETL Project

📌 Project Overview
This project demonstrates how to connect to the OpenWeather API, extract weather data for multiple cities, transform the data into a clean format using Pandas, and store it for future analysis. The goal is to build a structured dataset that can be used for exploratory analysis and visualization.

🌍 Data Source
API Provider: OpenWeather

Data Type: Current weather data (temperature, humidity, wind speed, conditions, timestamp)

Access Method: REST API with API key authentication

🔄 ETL Process
Extract → Transform → Load (ETL):

Extract:

Connect to the OpenWeather API using an API key.

Retrieve weather data for at least 3 cities.

Transform:

Organize data into a Pandas DataFrame.

Rename columns for clarity.

Convert data types (temperature → float, humidity → int, wind speed → float).

Format date and time from UNIX timestamp.

Load:

Store the cleaned dataset in one of the following formats:

CSV file (weather_data.csv)

Excel file (weather_data.xlsx)

SQLite database (weather_data.db)

🛠 Tools Used
Python (programming language)

Requests (API calls)

Pandas (data transformation and analysis)

SQLite3 (optional database storage)

CSV/Excel (data storage formats)

📝 Steps Taken
Created an OpenWeather account and generated an API key.

Connected to the API and extracted weather data for Lagos, London, and New York.

Parsed JSON responses to extract relevant fields:

City Name

Temperature (°C)

Humidity (%)

Weather Condition

Wind Speed (m/s)

Date & Time

Transformed the data into a Pandas DataFrame.

Cleaned and renamed columns, converted data types.

Stored the dataset in CSV, Excel, and SQLite formats.

Performed basic analysis:

Compared temperatures across cities.

Identified the city with the highest humidity.

Compared weather conditions.

📊 Key Findings
Temperature Comparison: Lagos recorded the highest temperature, London the lowest.

Humidity Levels: Lagos had the highest humidity among the sampled cities.

Weather Conditions: Each city displayed distinct weather conditions (e.g., scattered clouds, light rain, clear sky).

Wind Speed: London had the strongest wind speed in the sample.
