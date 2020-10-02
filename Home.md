# Data analytics server

The Data Analytics server is a collection of data analytics methods available as web service through a common API. The Data Analytics server covers methods such as data summarization and feature extraction, dimensionality reduction, clustering, anomaly detection and prediction.

You can find instructions about how to install and use the Data Analytics server [here](wiki/Installation).

The Data Analytics Server covers the following categories of methods.

## Data manipulation

Services for filtering, mutating, etc. the input data.

* [Filter](wiki/filter)
* [Mutate](wiki/mutate)

## Feature extraction

Services for extracting summaries and features from the input data.

* [Summary statistics](wiki/summary)
* [Group Summarization](wiki/group_summarization)
* [Counting service](wiki/count)
* [Histogram](wiki/histogram)

## Dimensionality reduction

Services for reducing the dimensionality of the input data.

* [Multidimensional Scaling (MDS)](wiki/mds)
* [Autoencoder (training)](wiki/autoencoder)
* [Autoencoder (encoding)](wiki/autoencoder_encode)

## Clustering

Services for identifying clusters in the input data.

* [k-means](wiki/kmeans)
* [DBSCAN](wiki/dbscan)


## Anomaly detection

Services for detecting anomalies in the input data.

* [Local Outlier Factor (LOF)](wiki/lof)
* [CUSUM](wiki/cusum)

## Time-series prediction

Services for predicting future values given the input data.

* [ARIMA (training)](wiki/arimatrain)
* [ARIMA (prediction)](wiki/arimapredict)

## Probabilistic prediction

Services for predicting labels for the input data.

* [Hidden Markov Model (HMM) (training)](wiki/hiddenmarkov_train)
* [Hidden Markov Model (HMM) (prediction)](wiki/hiddenmarkov_predict)

## Graph construction

Services for constructing graph representations of the input data, to be used in graph-based visualizations.

* [k-partite graph](wiki/kpartite)
* [Multi-objective graph](wiki/multiobjective)

