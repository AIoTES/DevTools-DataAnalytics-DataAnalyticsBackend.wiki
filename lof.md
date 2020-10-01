# LOF
The LOF (Local Outlier Factor) service is an anomaly detection method. It considers each record as a multi-dimensional point and marks points as outliers based on the local point density around them.

The data input of the LOF service is an array of JSON objects. The service accepts the following options:

* `attributes`: The names of the input data attributes to use as point coordinates.
* `nNeigh`: The number of nearest neighbors to consider for the computation of the local density. The larger the number, the less sensitive the method is in characterizing a point as outlier.
* `threshold`: A threshold value for characterizing a measurement as normal or outlier. Higher thresholds make the method less sensitive in characterizing a point as outlier.

An example call of the LOF service can be seen below.

**URL**: http://localhost:8081/lof   

**Method**: POST

**Header**: Content-Type: application/json

**Body**: 

```json
{
    "data": [
        {"value": 11, "measurementDate": "2018-05-21T15:55:26.000+0300"},
        {"value": 36, "measurementDate": "2018-05-21T16:11:29.000+0300"},
        {"value": 39, "measurementDate": "2018-05-21T16:12:50.000+0300"},
        {"value": 14, "measurementDate": "2018-05-21T16:24:53.000+0300"},
        {"value": 9, "measurementDate": "2018-05-21T16:28:31.000+0300"},
        {"value": 7, "measurementDate": "2018-05-21T16:30:10.000+0300"},
        {"value": 9, "measurementDate": "2018-05-21T17:29:59.000+0300"},
        {"value": 11, "measurementDate": "2018-05-21T17:44:38.000+0300"},
        {"value": 4, "measurementDate": "2018-05-21T18:44:27.000+0300"},
        {"value": 23, "measurementDate": "2018-05-21T19:23:24.000+0300"},
        {"value": 21, "measurementDate": "2018-05-21T19:59:35.000+0300"},
        {"value": 21, "measurementDate": "2018-05-21T20:02:28.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T20:39:12.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T20:57:20.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T20:58:19.000+0300"},
        {"value": 16, "measurementDate": "2018-05-21T21:05:35.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T21:20:22.000+0300"},
        {"value": 16, "measurementDate": "2018-05-21T21:21:54.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T21:23:45.000+0300"},
        {"value": 16, "measurementDate": "2018-05-21T21:34:01.000+0300"},
        {"value": 21, "measurementDate": "2018-05-21T22:03:18.000+0300"},
        {"value": 19, "measurementDate": "2018-05-21T22:08:41.000+0300"},
        {"value": 17, "measurementDate": "2018-05-21T22:09:13.000+0300"}
    ],
    "options": {
        "attributes": ["value"],
        "nNeigh": 5,
        "threshold": 1
    }
}
```    

The output of the LOF service consists of the input records, each enhanced with the following attributes:

* `anomalyScore`: The amount of "outlierness" of the record. It is a negative value, with smaller values denoting "more outlying" points.
* `anomalyLabel`: A string indicating if a point is normal or outlier.

The expected output of the aforementioned input is the following:

```json
[
    {
        "value": 11,
        "measurementDate": "2018-05-21T15:55:26.000+0300",
        "anomalyScore": -1.0434527271432645,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 36,
        "measurementDate": "2018-05-21T16:11:29.000+0300",
        "anomalyScore": -3.2242053034291303,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 39,
        "measurementDate": "2018-05-21T16:12:50.000+0300",
        "anomalyScore": -3.642750197898478,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 14,
        "measurementDate": "2018-05-21T16:24:53.000+0300",
        "anomalyScore": -4.201048828427226,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 9,
        "measurementDate": "2018-05-21T16:28:31.000+0300",
        "anomalyScore": -1.044360876484627,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 7,
        "measurementDate": "2018-05-21T16:30:10.000+0300",
        "anomalyScore": -1.093175233903024,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 9,
        "measurementDate": "2018-05-21T17:29:59.000+0300",
        "anomalyScore": -1.097373103117007,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 11,
        "measurementDate": "2018-05-21T17:44:38.000+0300",
        "anomalyScore": -1.036948856864228,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 4,
        "measurementDate": "2018-05-21T18:44:27.000+0300",
        "anomalyScore": -1.2739641169478326,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 23,
        "measurementDate": "2018-05-21T19:23:24.000+0300",
        "anomalyScore": -4.652772434835277,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 21,
        "measurementDate": "2018-05-21T19:59:35.000+0300",
        "anomalyScore": -4.194122941806104,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 21,
        "measurementDate": "2018-05-21T20:02:28.000+0300",
        "anomalyScore": -4.194122941806104,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T20:39:12.000+0300",
        "anomalyScore": -0.9413568568524298,
        "anomalyLabel": "Normal"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T20:57:20.000+0300",
        "anomalyScore": -0.9413568568524298,
        "anomalyLabel": "Normal"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T20:58:19.000+0300",
        "anomalyScore": -1.0206131764711386,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 16,
        "measurementDate": "2018-05-21T21:05:35.000+0300",
        "anomalyScore": -2.5183184370402514,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T21:20:22.000+0300",
        "anomalyScore": -1.0686728092104447,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 16,
        "measurementDate": "2018-05-21T21:21:54.000+0300",
        "anomalyScore": -2.599732236558892,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T21:23:45.000+0300",
        "anomalyScore": -1.0180629340431924,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 16,
        "measurementDate": "2018-05-21T21:34:01.000+0300",
        "anomalyScore": -2.539821671002075,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 21,
        "measurementDate": "2018-05-21T22:03:18.000+0300",
        "anomalyScore": -4.194122941806104,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 19,
        "measurementDate": "2018-05-21T22:08:41.000+0300",
        "anomalyScore": -5.644073900021354,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 17,
        "measurementDate": "2018-05-21T22:09:13.000+0300",
        "anomalyScore": -1.0206459649470334,
        "anomalyLabel": "Outlier"
    }
]
```

