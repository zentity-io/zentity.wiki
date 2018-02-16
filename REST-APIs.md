## <a name="rest-apis">REST APIs</a>

### <a name="resolution-api">Resolution API</a>

Runs an entity resolution job and returns the results.

The request accepts two endpoints:

```javascript
POST _zentity/resolution
POST _zentity/resolution/{entity_type}
```

**Example request:**

This example request resolves a `person` identified by a `name`, a `dob`, and two `phone` values, while limiting the
search to one index called `users_index` ane two resolvers called `name_dob` and `name_phone`.

```javascript
POST _zentity/resolution/person?pretty
{
  "attributes": {
    "name": "Alice Jones",
    "dob": "1984-01-01",
    "phone": [
      "555-123-4567",
      "555-987-6543"
    ]
  },
  "filter_indices": [
    "users_index"
  ],
  "filter_resolvers": [
    "name_dob",
    "name_phone"
  ]
}
```

**Example response:**

This example response took 64 milliseconds and returned 2 hits. The `_source` field contains the fields and values
as they exist in the document indexed in Elasticsearch. The `_attributes` field contains any values from the
`_source` field that can be mapped to the [`"attributes"`](#entity-models.attributes) field of the entity model.
The `_hop` field shows the level of recursion at which the document was fetched. Entities with many documents can
span many hops if they have highly varied attribute values.

```javascript
{
  "took": 64,
  "hits": {
    "total": 2,
    "hits": [
      {
        "_index": "users_index",
        "_type": "doc",
        "_id": "iaCn-mABDJZDR09hUNon",
        "_hop": 0,
        "_attributes": {
          "city": "Beverly Halls",
          "first_name": "Alice",
          "last_name": "Jones",
          "phone": "555 123 4567",
          "state": "CA",
          "street": "123 Main St",
          "zip": "90210-0000"
        },
        "_source": {
          "@version": "1",
          "city": "Beverly Halls",
          "fname": "Alice",
          "lname": "Jones",
          "phone": "555 987 6543",
          "state": "CA",
          "street": "123 Main St",
          "zip": "90210-0000"
        }
      },
      {
        "_index": "users_index",
        "_type": "doc",
        "_id": "iqCn-mABDJZDR09hUNoo",
        "_hop": 0,
        "_attributes": {
          "city": "Beverly Hills",
          "first_name": "Alice",
          "last_name": "Jones",
          "phone": "(555)-987-6543",
          "state": "CA",
          "street": "123 W Main Street",
          "zip": "90210"
        }
        "_source": {
          "@version": "1",
          "city": "Beverly Hills",
          "fname": "Alice",
          "lname": "Jones",
          "phone": "(555)-987-6543",
          "state": "CA",
          "street": "123 W Main Street",
          "zip": "90210"
        }
      }
    ]
  }
}
```

**URL query string parameters:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`_attributes`|Boolean|`true`|No|Return the `_attributes` field in each doc.|
|`_source`|Boolean|`true`|No|Return the `_source` field in each doc.|
|`hits`|Boolean|`true`|No|Return the `hits` field in the response.|
|`max_docs_per_query`|Integer|`1000`|No|Maximum number of docs per query result.|
|`max_hops`|Integer|`100`|No|Maximum level of recursion.|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|
|`profile`|Boolean|`false`|No|[Profile](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-profile.html) each query. Used for debugging.|
|`queries`|Boolean|`false`|No|Return the `queries` field in the response. Used for debugging.|

**Request body parameters:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`attributes`|Object| |Yes|The initial attribute values to search.|
|`entity_type`|String| |Depends|The entity type. Required if `model` is not specified.|
|`filter_indices`|Array| |No|The names of indices to limit the job to.|
|`filter_resolvers`|Array| |No|The names of resolvers to limit the job to.|
|`model`|Object| |Depends|The entity model. Required if `entity_type` is not specified.|

**Notes:**

- If you define an `entity_type`, zentity will use its model from the `.zentity-models` index.
- If you don't define an `entity_type`, then you must include a `model` object in the request body.
- You can define an `entity_type` in the request body or the URL, but not both.

**Tips:**

- If you only need to search a few indices, name them in the `filter_indices` parameter to prevent the job from
searching each index in the entity model at each hop.
- Beware if your data is ***transactional*** or has ***many duplicates***. You might need to lower the values of
`max_hops` and `max_docs_per_query` if your jobs are timing out.


### <a name="models-api">Models API</a>

#### Get all entity models

```javascript
GET _zentity/models
```

Returns all entity models from the `.zentity-models` index.

**URL Params:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|


#### Get an entity model

```javascript
GET _zentity/models/{entity_type}
```

Returns the entity model for a given `entity_type` from the `.zentity-models` index.

**URL Params:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`entity_type`|String| |Yes|Entity type.|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|


#### Create an entity model

Creates an entity model for a given `entity_type` and puts it in the `.zentity-models` index.
Returns an error if an entity model already exists for that `entity_type`.

```javascript
POST _zentity/models/{entity_type}
{
  "attributes": {
    ATTRIBUTE: {
      MATCHER: QUERY_TEMPLATE,
      ...
    },
    ...
  },
  "indices": {
    INDEX: {
      ATTRIBUTE.MATCHER: FIELD,
      ...
    },
    ...
  },
  "resolvers": {
    RESOLVER: [
      ATTRIBUTE,
      ...
    ],
    ...
  }
}
```

**URL Params:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`entity_type`|String| |Yes|Entity type.|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|


#### Update an entity model

Updates an entity model for a given `entity_type`.
Creates the entity model if it does not already exist.

```javascript
PUT _zentity/models/{entity_type}
{
  "attributes": {
    ATTRIBUTE: {
      MATCHER: QUERY_TEMPLATE,
      ...
    },
    ...
  },
  "indices": {
    INDEX: {
      ATTRIBUTE.MATCHER: FIELD,
      ...
    },
    ...
  },
  "resolvers": {
    RESOLVER: [
      ATTRIBUTE,
      ...
    ],
    ...
  }
}
```

**URL Params:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`entity_type`|String| |Yes|Entity type.|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|


#### Delete an entity model

Deletes the entity model for a given `entity_type` from the `.zentity-models` index.

```javascript
DELETE _zentity/models/{entity_type}
```



**URL Params:**

|Param|Type|Default|Required|Description|
|-----|----|-------|--------|-----------|
|`entity_type`|String| |Yes|Entity type.|
|`pretty`|Boolean|`false`|No|Indents the JSON response data.|


## <a name="license">License</a>

```
This software is licensed under the Apache License, version 2 ("ALv2"), quoted below.

Licensed under the Apache License, Version 2.0 (the "License"); you may not
use this file except in compliance with the License. You may obtain a copy of
the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
License for the specific language governing permissions and limitations under
the License.
```
