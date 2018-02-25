## Step 1. Install Elasticsearch

Download: [https://www.elastic.co/downloads/elasticsearch](https://www.elastic.co/downloads/elasticsearch)


## Step 2. Install zentity

You can install zentity either from a remote URL or a local file.

### Install from remote URL

1. Browse the **[releases](https://github.com/zentity-io/zentity/releases)**.
2. Find a release that matches your version of Elasticsearch. Copy the name of the .zip file.
3. Install the plugin using the `elasticsearch-plugin` script that comes with Elasticsearch.

Example:

`elasticsearch-plugin install https://github.com/zentity-io/zentity/releases/download/zentity-0.1.1-beta.1/zentity-0.1.1-beta.1-elasticsearch-6.2.2.zip`


### Install from local file

1. Browse the **[releases](https://github.com/zentity-io/zentity/releases)**.
2. Find a release that matches your version of Elasticsearch. Download the .zip file.
4. Install the plugin using the `elasticsearch-plugin` script that comes with Elasticsearch.

Example:

`elasticsearch-plugin install file:///path/to/zentity-0.1.1-beta.1-elasticsearch-6.2.2.zip`


## Step 3. Verify installation

**Example request:**

`GET http://localhost:9200/_zentity`

**Example response:**

```javascript
{
  "name": "zentity",
  "description": "Real-time entity resolution for Elasticsearch.",
  "website": "https://zentity.io",
  "version": {
    "zentity": "0.1.1-beta.1",
    "elasticsearch": "6.2.2"
  }
}
```


## Next

[Basic Usage](Basic-Usage)