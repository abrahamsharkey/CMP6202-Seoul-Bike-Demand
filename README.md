# Predicting hourly bike rentals in Seoul

This project uses weather, time of day and calendar information to predict how many bikes will be rented each hour in Seoul. The aim is to help the bike sharing service plan for busy periods.

## Dataset

The [original CSV](data/raw/SeoulBikeData.csv) contains 8,760 hourly records and 14 columns. The models predict `Rented Bike Count`.

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand) (accessed 3 October 2026)
- Citation: [Seoul Bike Sharing Demand (2020)](https://doi.org/10.24432/C5F62R)
- Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

## Results

The first 7,008 hours were used for training and validation. In each of the five validation periods, the models were trained only on earlier hours. The final 1,752 hours were kept for testing.

| Model | Test mean absolute error (rentals per hour) |
| --- | ---: |
| Ridge regression | 327.16 |
| Random forest | 365.16 |
| Calendar baseline (weekday and hour) | 373.39 |

The random forest had the lowest validation error, but Ridge was more accurate on the final test. Shuffling humidity increased Ridge’s test error the most. For the random forest, shuffling the hour of day made the biggest difference.

## How to run

Both notebooks were run using Python 3.13.16.

From the project folder, install the dependencies:

```sh
python -m pip install -r requirements.txt
```

Open the notebooks in VS Code or Jupyter, select the same Python environment and run all cells in this order:

1. [Explore the data](notebooks/01_data_exploration.ipynb)
2. [Train and evaluate the models](notebooks/02_modelling.ipynb)

The notebooks save the [figures](reports/figures/) and [results tables](reports/tables/).
