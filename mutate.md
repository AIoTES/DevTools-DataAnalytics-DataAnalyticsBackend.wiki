# Mutate
The mutate service enhances the input data with additional attributes. Currently it can only enhance them with the row ID as an addtional attribute.

The input data is in the form of an array of JSON objects. The service options is a JSON object with the names of the additional attributes as keys and expressions on how to compute each one as values. Currently the only expression available is the `$rowidx` expression, which adds the row index as an additional attribute.

An example call of the mutate service can be seen below.

**URL**: http://localhost:8081/mutate  

**Method**: POST

**Header**: Content-Type: application/json

**Body**: 

```json
{
  "data": [
      {
          "id": "1",
          "label": "A"
      },
      {
          "id": "2",
          "label": "A"
      },
      {
          "id": "3",
          "label": "B"
      },
      {
          "id": "4",
          "label": "A"
      },
      {
          "id": "5",
          "label": "C"
      },
      {
          "id": "6",
          "label": "C"
      },
      {
          "id": "7",
          "label": "D"
      },
      {
          "id": "8",
          "label": "B"
      },
      {
          "id": "9",
          "label": "A"
      },
      {
          "id": "10",
          "label": "C"
      }
  ],
  "options": {
      "index": "$rowidx"
  }
}
```

The output of the mutate service is the input data, enhanced with the additional attributes.

The expected output of the aforementioned input is the following:

```json
[
  {
      "id": "1",
      "label": "A",
      "index": 0
  },
  {
      "id": "2",
      "label": "A",
      "index": 1
  },
  {
      "id": "3",
      "label": "B",
      "index": 2
  },
  {
      "id": "4",
      "label": "A",
      "index": 3
  },
  {
      "id": "5",
      "label": "C",
      "index": 4
  },
  {
      "id": "6",
      "label": "C",
      "index": 5
  },
  {
      "id": "7",
      "label": "D",
      "index": 6
  },
  {
      "id": "8",
      "label": "B",
      "index": 7
  },
  {
      "id": "9",
      "label": "A",
      "index": 8
  },
  {
      "id": "10",
      "label": "C",
      "index": 9
  }
]
```