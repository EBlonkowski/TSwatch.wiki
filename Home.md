Welcome to the TSwatch wiki!


# What Is TSwatch?

TSwatch is a timeseries visualisation application. It is made to easily visualize time series data of many different types: financial, sensor... It is a productivity tool for R data analysts.

I noticed that I was spending a lot of time plotting the same graphs over and over. Sure they are easy to do, but when there is some columns/date selection or when we want to layer several time series together, I find that I does take me some time and kinds of break the flow of my analysis.
With TSwatch if you have any timeseries data you can just call 
`look_at_ts(your_ts_data)` and you will have immediately access to most of the basic plots to get a quick understanding of your data.

# Architecture

## Tidy data and Tsibble

TSwatch follows tidy data practices (see H. Wickham [tidy data 2014](https://www.jstatsoft.org/article/view/v059i10)) which are a way to present data that is standardized and easy to manipulate. For time series this paradigm as been embraced by the Tsibble package and related tools. Tswatch uses internally tsibble data frames.

## Structure of tsibbles

Tsibbles are a table like structure, very similar to the standard's R data.frame or tibbles from the tidyverse. However they contain a few distinguished columns.

+ The **index** column is the column that contains the time index of the time series. Each tsibble contains a unique index columns (although it does not have to be named "index").

+ **Measured** columns are any number of columns that describe measurements. They are variables in the tidy data sense. An example of measured columns are temperature, humidity... Having multiple measured columns allows one to store *multivariate* time series.

+ 0, 1 or many **key** columns. Currently we only support 0 or 1 key column in tswatch. The key value is typically categorical (aka a factor) that identifies a particular time series within the dataset. In effect, the key columns allows us to have multiple time series in one tsibble.

In practice there is some ambiguity between having multiple keys columns and multiple measured columns. For example if we have a time series of weather data for one city where we measure temperature and humidity then we have a choice between the following to formats:

* The **wide** format, which has 2 measures columns
|Datetime|Temperature|Humidity|
|--------|-----------|--------|
|8am     |17C        |0.4     |
|8am     |17C        |0.4     |
|...     |...        |...     |
|8am     |17C        |0.4     |