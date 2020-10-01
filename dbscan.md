# DBSCAN
The DBSCAN method is used to cluster data in groups of similar attributes. Each record is considered as a multi-dimensional numerical vector. Vectors that are close to each other in the vector space are put in the same cluster. The DBSCAN method is density-based, so that clusters are generated automatically according to dense areas of the input space. The number of clusters generated is automatically determined according to the density-related parameters specified by the user.

The input data to the DBSCAN service is an array of JSON objects. The service accepts the following options:

* `attributes`: The names of the input data attributes to use as point coordinates.
* `eps`: The maximum distance between two samples for one to be considered as in the neighborhood of the other.
* `min_samples`: The number of samples in a neighborhood for a point to be considered as a core point. This includes the point itself.
* `metric`: The metric to use when calculating distance between instances in a feature array. Valid metrics for service:  ['cityblock', 'cosine', 'euclidean', 'l1', 'l2', 'manhattan'].

An example call of the k-means service is shown below.

**URL**: http://localhost:8081/dbscan   

**Method**: POST

**Header**: Content-Type: application/json

**Body example**: 

```json
{
    "data": [
        {"x": 20.3338847898911, "y": 70.9608018911035},
        {"x": 26.5165713494385, "y": 46.4862383887838},
        {"x": 22.5405564503676, "y": 68.9679382342013},
        {"x": 29.9393973268233, "y": 43.4853462432036},
        {"x": 13.05480068866, "y": 76.3221641119346},
        {"x": 25.2384254905452, "y": 68.9133633755761},
        {"x": 23.1553508372478, "y": 60.8484183471996},
        {"x": 34.7867591608082, "y": 62.374536303667},
        {"x": 35.4109048886794, "y": 58.8987189980316},
        {"x": 38.5175405140372, "y": 56.1424244109387},
        {"x": 97.1865108432285, "y": 79.0764314181978},
        {"x": 68.0550425292563, "y": 68.7145731834059},
        {"x": 76.9587226195596, "y": 84.0134969582564},
        {"x": 77.8924457763679, "y": 94.2337408933988},
        {"x": 95.1270061424319, "y": 81.5486319091794},
        {"x": 60.3422905089889, "y": 75.1475592989026},
        {"x": 97.8872293428121, "y": 102.366600071028},
        {"x": 75.6921793935179, "y": 82.1061642879839},
        {"x": 90.3069726352579, "y": 75.0050125673137},
        {"x": 85.812705720906, "y": 86.1304198438951}
    ],
    "options": {
        "attributes": ["x", "y"],
        "eps": 10,
        "min_samples": 3,
        "metric": "euclidean"
    }
}
```

The output of the DBSCAN service consists of the input records, each enhanced with the `clusterLabel` attribute, which is the (0-based) index of the cluster it belongs to. A cluster label of -1 denotes an outlier, that has not been categorized in any of the found clusters.

The expected output of the aforementioned input is the following:

```json
[
    {"x":20.3338847898911,"y":70.9608018911035,"clusterLabel":0},
    {"x":26.5165713494385,"y":46.4862383887838,"clusterLabel":-1},
    {"x":22.5405564503676,"y":68.9679382342013,"clusterLabel":0},
    {"x":29.9393973268233,"y":43.4853462432036,"clusterLabel":-1},
    {"x":13.05480068866,"y":76.3221641119346,"clusterLabel":0},
    {"x":25.2384254905452,"y":68.9133633755761,"clusterLabel":0},
    {"x":23.1553508372478,"y":60.8484183471996,"clusterLabel":0},
    {"x":34.7867591608082,"y":62.374536303667,"clusterLabel":1},
    {"x":35.4109048886794,"y":58.8987189980316,"clusterLabel":1},
    {"x":38.5175405140372,"y":56.1424244109387,"clusterLabel":1},
    {"x":97.1865108432285,"y":79.0764314181978,"clusterLabel":2},
    {"x":68.0550425292563,"y":68.7145731834059,"clusterLabel":-1},
    {"x":76.9587226195596,"y":84.0134969582564,"clusterLabel":3},
    {"x":77.8924457763679,"y":94.2337408933988,"clusterLabel":-1},
    {"x":95.1270061424319,"y":81.5486319091794,"clusterLabel":2},
    {"x":60.3422905089889,"y":75.1475592989026,"clusterLabel":-1},
    {"x":97.8872293428121,"y":102.366600071028,"clusterLabel":-1},
    {"x":75.6921793935179,"y":82.1061642879839,"clusterLabel":3},
    {"x":90.3069726352579,"y":75.0050125673137,"clusterLabel":2},
    {"x":85.812705720906,"y":86.1304198438951,"clusterLabel":3}
]
```
