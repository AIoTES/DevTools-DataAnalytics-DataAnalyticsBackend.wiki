# Histogram
The histogram service computes a histogram for a specific attribute of the input data. The input data are in the form of an array of JSON objects. The service accepts the following options:

* `attribute`: The input data attribute for which to compute the histogram. The attribute of interest should be a numeric attribute, taking values in a continuous range.
* `domain`: The domain of the input data attribute, i.e. the considered range of values that it can take.
* `bins`: The number of bins of the histogram.

An example call of the histogram service can be seen below.

**URL**: http://localhost:8081/histogram 

**Method**: POST

**Header**: Content-Type: application/json

**Body example**: 

```json
{
    "data": [
        {"id": "1", "value": 3},
        {"id": "2", "value": 2},
        {"id": "3", "value": 5},
        {"id": "4", "value": 4},
        {"id": "5", "value": 2},
        {"id": "6", "value": 2},
        {"id": "7", "value": 6},
        {"id": "8", "value": 8},
        {"id": "9", "value": 1},
        {"id": "10", "value": 3}
    ],
    "options": {
        "attribute": "value",
        "domain": [0, 10],
        "bins": 2
    }
}
```

The output of the histogram service is an array of JSON objects, each describing a histogram bin and containing the following attributes:

* `label`: The bin label, as a string in the form of a value range.
* `value`: The size of the bin.

The expected output of the aforementioned input is the following:

```json
[
    {"label":"[0, 5)","value":7},
    {"label":"[5, 10)","value":3}
]
```