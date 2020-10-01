# CUSUM
CUSUM (Cumulative Sum) is an anomaly detection method, based on the accumulated values of the input time-series and comparing them to a threshold computed using the first part of the time-series. The input to the CUSUM service is a time-series, as an array of JSON objects, an a set of options:

* `attributes`: An array of the names of attributes of interest. They must come from the attributes of the input JSON objects.
* `training_data_percentage`: A number in the range [0, 1] specifying the ratio of data to use as training data, for the calcultion of the threshold values. The training data are drawn from the beginning of the time-series.
* `threshold_factor`: A positive scaling factor used to adjust the sensitivity of the method. Higher values will consider less measurements as anomalous.

An example call of the CUSUM service is shown below.


**URL**: http://localhost:8081/cusum  

**Method**: POST

**Header**: Content-Type: application/json

**Body example**: 

```json
{
    "data": [{
            "value": 13,
            "measurementDate": "04-05-2018"
        },
        {
            "value": 14,
            "measurementDate": "02-09-2018"
        },
        {
            "value": 13,
            "measurementDate": "03-08-2018"
        },
        {
            "value": 10,
            "measurementDate": "07-04-2018"
        },
        {
            "value": 17,
            "measurementDate": "01-07-2018"
        },
        {
            "value": 16,
            "measurementDate": "03-12-2018"
        },
        {
            "value": 11,
            "measurementDate": "02-10-2018"
        },
        {
            "value": 18,
            "measurementDate": "07-10-2018"
        },
        {
            "value": 19,
            "measurementDate": "05-12-2018"
        },
        {
            "value": 13,
            "measurementDate": "07-05-2018"
        }
    ],
    "options": {
        "attributes": ["value"],
        "training_data_percentage": 0.2,
        "threshold_factor": 5
    }
}
```   

The output of the CUSUM service is similar to the input data array, where each array record is enhanced with the following attributes:

* `highsum`: The anomaly score for positive values (i.e. for anomalies in the positive direction).
* `lowsum`: The anomaly score for negative values (i.e. for anomalies in the negative direction).
* `anomalyLabel`: A string label marking each measuremnt as normal or outlier.

The expected output of the aforementioned input is the following:

```json
[
    {
        "value": 13,
        "measurementDate": "04-05-2018",
        "highsum": 0,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 14,
        "measurementDate": "02-09-2018",
        "highsum": 0,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 13,
        "measurementDate": "03-08-2018",
        "highsum": 0,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 10,
        "measurementDate": "07-04-2018",
        "highsum": 0,
        "lowsum": -0.6715728752538097,
        "anomalyLabel": "Normal"
    },
    {
        "value": 17,
        "measurementDate": "01-07-2018",
        "highsum": 0.6715728752538097,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 16,
        "measurementDate": "03-12-2018",
        "highsum": 0.3431457505076181,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 11,
        "measurementDate": "02-10-2018",
        "highsum": 0,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 18,
        "measurementDate": "07-10-2018",
        "highsum": 1.6715728752538097,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    },
    {
        "value": 19,
        "measurementDate": "05-12-2018",
        "highsum": 4.3431457505076185,
        "lowsum": 0,
        "anomalyLabel": "Outlier"
    },
    {
        "value": 13,
        "measurementDate": "07-05-2018",
        "highsum": 1.0147186257614265,
        "lowsum": 0,
        "anomalyLabel": "Normal"
    }
]
```
    