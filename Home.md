# Data analytics server

The Data Analytics server is a collection of data analytics methods available as web service through a common API. The Data Analytics server covers methods such as data summarization and feature extraction, dimensionality reduction, clustering, anomaly detection and prediction.

You can find instructions about how to install and use the Data Analytics server [here](wiki/Installation.md).

The Data Analytics Server covers the following categories of methods.

## Data manipulation

Services for filtering, mutating, etc. the input data.

* [Filter](wiki/filter.md)
* [Mutate](mutate.md)

## Feature extraction

Services for extracting summaries and features from the input data.

* [Summary statistics](summary.md)
* [Group Summarization](group_summarization.md)
* [Counting service](count.md)
* [Histogram](histogram.md)

## Dimensionality reduction

Services for reducing the dimensionality of the input data.

* [Multidimensional Scaling (MDS)](mds.md)
* [Autoencoder (training)](autoencoder.md)
* [Autoencoder (encoding)](autoencoder_encode.md)

## Clustering

Services for identifying clusters in the input data.

* [k-means](kmeans.md)
* [DBSCAN](dbscan.md)


## Anomaly detection

Services for detecting anomalies in the input data.

* [Local Outlier Factor (LOF)](lof.md)
* [CUSUM](cusum.md)

## Time-series prediction

Services for predicting future values given the input data.

* [ARIMA (training)](arimatrain.md)
* [ARIMA (prediction)](arimapredict.md)

## Probabilistic prediction

Services for predicting labels for the input data.

* [Hidden Markov Model (HMM) (training)](hiddenmarkov_train.md)
* [Hidden Markov Model (HMM) (prediction)](hiddenmarkov_predict.md)

## Graph construction

Services for constructing graph representations of the input data, to be used in graph-based visualizations.

* [k-partite graph](kpartite.md)
* [Multi-objective graph](multiobjective.md)

