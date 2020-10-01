# Filter
The filter service filters the input data based on specified value ranges. The input data is in the form of an array of JSON objects. The service options are the following:

* `range`: An array of range descriptions, each describing a filtering range to apply.

Each filtering range is a JSON object with the following attributes:

* `attribute`: The name of the input data attribute based on which to filter the data.
* `min`: The lower limit of the range. Values less than this will be discarded.
* `max`: Tha upper limit of the range. Values greater than this will be discarded.

An example call of the filter service is shown below.


**URL**: http://localhost:8081/filter 

**Method**: POST

**Header**: Content-Type: application/json

**Body**: 

```json
{
    "data": [{
            "id": 1,
            "label": "A"
        },
        {
            "id": 2,
            "label": "A"
        },
        {
            "id": 3,
            "label": "B"
        },
        {
            "id": 4,
            "label": "A"
        },
        {
            "id": 5,
            "label": "C"
        },
        {
            "id": 6,
            "label": "C"
        },
        {
            "id": 7,
            "label": "D"
        },
        {
            "id": 8,
            "label": "B"
        },
        {
            "id": 9,
            "label": "A"
        },
        {
            "id": 10,
            "label": "C"
        }
    ],
    "options": {
        "range": [{
            "attribute": "id",
            "min": 3,
            "max": 9
        }]
    }
}
```

The output of the filter service consists of the filtered data.

The expected output of the aforementioned input is the following:

```json
[
    {
        "id": 3,
        "label": "B"
    },
    {
        "id": 4,
        "label": "A"
    },
    {
        "id": 5,
        "label": "C"
    },
    {
        "id": 6,
        "label": "C"
    },
    {
        "id": 7,
        "label": "D"
    },
    {
        "id": 8,
        "label": "B"
    },
    {
        "id": 9,
        "label": "A"
    }
]
```