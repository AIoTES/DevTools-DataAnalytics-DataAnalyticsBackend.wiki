# Data analytics server

The Data Analytics server is a nodejs application that exposes an API for using data analytics methods. In order to run this application use the following command:

**docker run -it -p 8081:8081 --name data-analysis-api docker-activage.satrd.es/data-analytics-server:0.2.2**

It will pull the corresponding image and run it. The application will be available on port 8081. If you want to change this, please change the "*-p 8081:8081*" of the aforementioned command. Make sure that you have first logged in to the AIoTES private Docker registry.

The data analytics server supports the following services.

## Data manipulation

Services for filtering, mutating, etc. the input data.

* [Filter](filter.md)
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

