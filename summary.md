# Summary statistics
The summary statistics service computes summary statistics for the input data, such as mean value, standard deviation, etc. The input data are in the form of an array of JSON objects. The service accepts the following options:

* `attribute`: The name of the input data attribute of interest, for which the summary statistics will be computed.

An example call of the summary service can be seen below.

**URL**: http://localhost:8081/summary 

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
        "attribute": "x"
    }
}
```

The output of the service is a JSON object with the following attributes:

* `count`: The number of records in the input data.
* `min`: The minimum value.
* `max`: The maximum value.
* `mean`: The mean value.
* `median`: The median value.
* `perc25`: The 25% percentile of the values.
* `perc75`: The 75% percentile of the values.
* `stdev`: The standard deviation.
* `skewness`: The skewness of the data distribution.
* `kyrtosis`: The kyrtosis of the data distribution.

The expected output of the aforementioned input is the following:

```json
[
    {
        "count": 20,
        "min": 13.05480068866,
        "max": 97.8872293428121,
        "mean": 54.73776485044126,
        "median": 49.42991551151305,
        "perc25": 22.1925192900739,
        "perc75": 86.43082723407115,
        "stdev": 30.327266807548998,
        "skewness": 0.1290609574886874,
        "kyrtosis": 1.2584072667268487
    }
]
```