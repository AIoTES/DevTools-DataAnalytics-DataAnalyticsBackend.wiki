# ARIMA training
This service can be used to train an ARIMA prediction model. An ARIMA model is used to predict future values of a time-series based on historical values. The input of the ARIMA train service is an existing time-series used for training, in the form of an array of JSON objects, as well as a set of options:

* `attribute`: The name of the data attribute of interest. It must be one of the attributes in the records of training array.
* `arOrder`: The order of the auto-regressive (AR) part of the ARIMA model.
* `iOrder`: The order of the integrative (I) part of the ARIMA model.
* `maOrder`: The order of the moving average (MA) part of the ARIMA model.

An example input is the following.

**URL**: http://localhost:8081/arimatrain  

**Method**: POST

**Header**: Content-Type: application/json

**Body**: 

```json
    {
        "data": [
            {
                "month": "1-01",
                "sales": 266
            },
            {
                "month": "1-02",
                "sales": 145.9
            },
            {
                "month": "1-03",
                "sales": 183.1
            },
            {
                "month": "1-04",
                "sales": 119.3
            },
            {
                "month": "1-05",
                "sales": 180.3
            },
            {
                "month": "1-06",
                "sales": 168.5
            },
            {
                "month": "1-07",
                "sales": 231.8
            },
            {
                "month": "1-08",
                "sales": 224.5
            },
            {
                "month": "1-09",
                "sales": 192.8
            },
            {
                "month": "1-10",
                "sales": 122.9
            },
            {
                "month": "1-11",
                "sales": 336.5
            },
            {
                "month": "1-12",
                "sales": 185.9
            },
            {
                "month": "2-01",
                "sales": 194.3
            },
            {
                "month": "2-02",
                "sales": 149.5
            },
            {
                "month": "2-03",
                "sales": 210.1
            },
            {
                "month": "2-04",
                "sales": 273.3
            },
            {
                "month": "2-05",
                "sales": 191.4
            },
            {
                "month": "2-06",
                "sales": 287
            },
            {
                "month": "2-07",
                "sales": 226
            },
            {
                "month": "2-08",
                "sales": 303.6
            },
            {
                "month": "2-09",
                "sales": 289.9
            },
            {
                "month": "2-10",
                "sales": 421.6
            },
            {
                "month": "2-11",
                "sales": 264.5
            },
            {
                "month": "2-12",
                "sales": 342.3
            },
            {
                "month": "3-01",
                "sales": 339.7
            },
            {
                "month": "3-02",
                "sales": 440.4
            },
            {
                "month": "3-03",
                "sales": 315.9
            },
            {
                "month": "3-04",
                "sales": 439.3
            },
            {
                "month": "3-05",
                "sales": 401.3
            },
            {
                "month": "3-06",
                "sales": 437.4
            },
            {
                "month": "3-07",
                "sales": 575.5
            },
            {
                "month": "3-08",
                "sales": 407.6
            },
            {
                "month": "3-09",
                "sales": 682
            },
            {
                "month": "3-10",
                "sales": 475.3
            },
            {
                "month": "3-11",
                "sales": 581.3
            },
            {
                "month": "3-12",
                "sales": 646.9
            }
        ],
        "options": {
            "attribute": "sales",
            "arOrder": 5,
            "iOrder": 1,
            "maOrder": 0
        }
    }
```
    
The output of the ARIMA training service consists of the model coefficients, as well as fit metrics evaluating the accuracy of the model on the input training data.

The expected output of the aforementioned input is the following:

```
    {
        "fitMetrics": {
            "MeanAbsoluteError": 52.727265184357194,
            "RootMeanSquareError": 67.37696895357806
        },
        "modelParameters": {
            "maparams": [],
            "arparams": [
                -1.1081649387064871,
                -0.6202996532484212,
                -0.3606032648659503,
                -0.12519979986838542,
                0.1289177282052022
            ],
            "k_diff": 1,
            "alpha": 0.05,
            "method": "css-mle",
            "sigma2": 4126.960187012523
        }
    }
```