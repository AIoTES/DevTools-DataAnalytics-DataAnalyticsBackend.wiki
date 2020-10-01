# Counting service
The counting service counts the number of occurencies of the values of a specific attribute in the input data. The input data is in the form of an array of JSON objects. The service accepts the following options:

* `attribute`: The name of the attribute to count. The values of this attribute will be considered as taking discrete values from a discrete set of possible values.

An example call of the counting service can be seen below.

**URL**: http://localhost:8081/count 

**Method**: POST

**Header**: Content-Type: application/json

**Body example**: 

```json
{
    "data": [
        {"id": "1", "label": "A"},
        {"id": "2", "label": "A"},
        {"id": "3", "label": "B"},
        {"id": "4", "label": "A"},
        {"id": "5", "label": "C"},
        {"id": "6", "label": "C"},
        {"id": "7", "label": "D"},
        {"id": "8", "label": "B"},
        {"id": "9", "label": "A"},
        {"id": "10", "label": "C"}
    ],
    "options": {
        "attribute": "label"
    }
}
```

The output of the counting service is an array of JSON objects, each containing the distinct values of the attribute of interest and the number of occurencies of each distinct value, in the `count` attribute.

The expected output of the aforementioned input is the following:

```json
[
    {"label":"A","count":4},
    {"label":"B","count":2},
    {"label":"C","count":3},
    {"label":"D","count":1}
]
```