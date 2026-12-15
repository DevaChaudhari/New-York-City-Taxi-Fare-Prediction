# New York City Taxi Fare Prediction

A regression project that predicts the fare of a New York City taxi trip from the pickup and dropoff GPS coordinates, the pickup time and the passenger count. Most of the work is in cleaning messy trip records and engineering distance and time features, then comparing a range of regression models.

## Architecture

![New York City Taxi Fare Prediction architecture](docs/architecture.png)

## Data

50,000 taxi trips with eight columns: fare amount, pickup date and time, pickup and dropoff longitude and latitude, and number of passengers. The notebook reads the [dataset](https://raw.githubusercontent.com/Premalatha-success/Datasets/main/TaxiFare.csv) directly from its URL.

## Data cleaning

Raw trip data contains records that cannot be real, so the notebook removes:

- negative fares and fares above a sensible upper limit
- trips with more than 6 passengers
- coordinates outside valid latitude and longitude ranges
- trips that fall outside a bounding box around New York City
- trips whose pickup and dropoff points are identical

## Feature engineering

| Feature | Why it helps |
| --- | --- |
| Haversine distance | Straight line trip distance on the Earth's surface |
| Chebyshev distance | A second distance measure closer to grid style streets |
| Distance to the airport (JFK) | Airport trips are often charged at fixed rates |
| Hour, weekday, day, week, month, year | Fares vary with time of day and rise over the years |

## What the analysis found

- Fares are right skewed: most fall between $2.50 and $20, with an average of $10 to $12.
- Most trips are 3 to 5 km and carry a single passenger.
- Fare and distance have a clear linear relationship, with horizontal bands that point to fixed airport fares.
- Trips are rarest around 5 am and peak around 7 pm, and the price per kilometre is highest early in the day.

## Models compared

Linear regression, polynomial regression, ridge regression, decision tree, K-nearest neighbours, support vector regression, a Keras neural network and XGBoost. XGBoost with early stopping is kept as the final model, and its feature importance plot confirms that trip distance drives the prediction.

## Tech stack

Python, pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, Matplotlib, seaborn, folium, Jupyter Notebook

## Running it

```bash
pip install pandas numpy scikit-learn xgboost tensorflow matplotlib seaborn folium haversine jupyter
jupyter notebook New-york-city-taxi-fare-prediction.ipynb
```

## Author

**Devendra Chaudhari** · [Portfolio](https://devachaudhari.github.io/Devendra-Portfolio/) · [LinkedIn](https://www.linkedin.com/in/devendra-chaudhari-40a79321a/)
