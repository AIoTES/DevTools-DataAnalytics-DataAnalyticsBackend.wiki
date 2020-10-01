# Group summarization
The group summarization service computes summary statistics for the input data, such as mean value, standard deviation, etc., computed per group, according to a group variable. The input data are in the form of an array of JSON objects. The service accepts the following options:

* `groupAttr`: The name of the attribute of the input data records to use for data grouping.
* `groupAttr2`: The name of a second attribute of the input data records to use for a 2nd level of grouping.
* `valueAttr`: The name of the attribute to summarize.
* `summaryFunction`: The name of the summarization function to use. Available options: 'count', 'sum', 'mean'
* `reshape`: Whether to reshape the output data (only for 2nd level grouping).
* `sort`: How to sort the returned values (ascending, descending, none).

An example call of the summary service can be seen below.

**URL**: http://localhost:8081/group_summarize 

**Method**: POST

**Header**: Content-Type: application/json

**Body example**:

```json
{
    "data": [
        {"id": "1", "label": "A", "value": 25.3},
        {"id": "2", "label": "A", "value": 12.5},
        {"id": "3", "label": "B", "value": 11.5},
        {"id": "4", "label": "A", "value": 28.7},
        {"id": "5", "label": "C", "value": 35.1},
        {"id": "6", "label": "C", "value": 12.8},
        {"id": "7", "label": "D", "value": 7.2},
        {"id": "8", "label": "B", "value": 5.9},
        {"id": "9", "label": "A", "value": 18.9},
        {"id": "10", "label": "C", "value": 22.0}
    ],
    "options": {
        "groupAttr": "label",
        "valueAttr": "value",
        "summaryFunction": "mean"
    }
}
```

The output of the service is a JSON object with the following attributes:

* `key`: The key of each group.
* `value`: The summarized value for each group.

The expected output of the aforementioned input is the following:

```json
[
    {
        "key": "A",
        "value": 21.35
    },
    {
        "key": "B",
        "value": 8.7
    },
    {
        "key": "C",
        "value": 23.3
    },
    {
        "key": "D",
        "value": 7.2
    }
]
```
