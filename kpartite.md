# k-partite graph
The k-partite graph service constructs a k-partite graph representation of the input data. The nodes of the k-partite graph correspond to the distinct values of the different types of attributes of the data. The edges of the graph connect attribute values that appear in the same record. A special type of node, namely `rowId` corresponds to the rows of the original data.

The input data to the k-partite graph service is in the form of an array of JSON objects. The service accepts the following options:

* `attributes`: The names of the attributes to consider for the construction of the k-partite graph.

An example call of the k-partite graph service can be seen below.


**URL**: http://localhost:8081/kpartite 

**Method**: POST

**Header**: Content-Type: application/json

**Body example**: 

```json
{
    "data": [
        {
            "userId": "15987997",
            "city": "Kozani",
            "retrievedCity": "New York"
        },
        {
            "userId": "171249307",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "1597526532",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "1869232392",
            "city": "London",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "851590080",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "1041443594",
            "city": "London",
            "retrievedCity": "New York"
        },
        {
            "userId": "2372652763",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "289661104",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "1557205512",
            "city": "New York",
            "retrievedCity": "Toronto"
        },
        {
            "userId": "3256786222",
            "city": "Madrid",
            "retrievedCity": "New York"
        }
    ],
    "options": {
        "attributes": ["city", "retrievedCity"]
    }
}
```

The output of the k-partite graph service is a JSON object consisting of the following attributes:

* `nodes`: The array of nodes of the k-partite graph.
* `edges`: The array of edges of the k-partite graph.

Each node of the graph is a JSON object containing the following attributes:

* `id`: A unique ID for the node.
* `type`: The type of the node, i.e. the name of the input data attribute it corresponds to.
* `value`: The value of the node, i.e. the value of the input data record for the specific attribute.
* `degree`: The degree of the node, i.e. the number of nodes it is connected to.

Each edge of the graph is a JSON object containing the following attributes:

* `source`: The ID of the source node.
* `target`: The ID of the target node.

The expected output of the aforementioned input is the following:

```json
{
    "nodes":[
        {"id":0,"type":"rowId","value":0,"degree":2},
        {"id":1,"type":"rowId","value":1,"degree":2},
        {"id":2,"type":"rowId","value":2,"degree":2},
        {"id":3,"type":"rowId","value":3,"degree":2},
        {"id":4,"type":"rowId","value":4,"degree":2},
        {"id":5,"type":"rowId","value":5,"degree":2},
        {"id":6,"type":"rowId","value":6,"degree":2},
        {"id":7,"type":"rowId","value":7,"degree":2},
        {"id":8,"type":"rowId","value":8,"degree":2},
        {"id":9,"type":"rowId","value":9,"degree":2},
        {"id":10,"type":"city","value":"Kozani","degree":1},
        {"id":11,"type":"city","value":"New York","degree":6},
        {"id":12,"type":"city","value":"London","degree":2},
        {"id":13,"type":"city","value":"Madrid","degree":1},
        {"id":14,"type":"retrievedCity","value":"New York","degree":3},
        {"id":15,"type":"retrievedCity","value":"Toronto","degree":7}
    ],
    "edges":[
        {"source":0,"target":10},
        {"source":0,"target":14},
        {"source":1,"target":11},
        {"source":1,"target":15},
        {"source":2,"target":11},
        {"source":2,"target":15},
        {"source":3,"target":12},
        {"source":3,"target":15},
        {"source":4,"target":11},
        {"source":4,"target":15},
        {"source":5,"target":12},
        {"source":5,"target":14},
        {"source":6,"target":11},
        {"source":6,"target":15},
        {"source":7,"target":11},
        {"source":7,"target":15},
        {"source":8,"target":11},
        {"source":8,"target":15},
        {"source":9,"target":13},
        {"source":9,"target":14}
    ]
}
```