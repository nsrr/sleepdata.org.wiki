# Datasets API

- [Get All Datasets](#get-all-datasets)
- [Get Dataset](#get-dataset)

## Get All Datasets

This endpoint retrieves datasets.

### HTTP Request

`GET https://sleepdata.org/datasets.json`

### Query Parameters

Parameter | Default | Description
----------|---------|------------
auth_token | `null` | (Optional) Include to access private datasets, using token found at https://sleepdata.org/token.
page | 1 | Increment over successive requests to retrieve all datasets. A request that return `[]` or a number of datasets less than 12 indicates the last page.

### Curl Examples

Get the first page of public datasets.

```shell
curl -i https://sleepdata.org/datasets.json
```

Get the second page of public datasets.
```shell
curl -i https://sleepdata.org/datasets.json?page=2
```

Get public and private datasets.

```shell
curl -i https://sleepdata.org/datasets.json?auth_token=NSRR_TOKEN
```

The above command returns JSON structured like this:

```json
[
   {  
      "name":"Sleep Heart Health Study",
      "description":"The Sleep Heart Health Study (SHHS) is...",
      "slug":"shhs",
      "released":true,
      "created_at":"2013-10-23T13:40:01.590-04:00",
      "updated_at":"2018-10-16T10:29:30.916-04:00",
      "creator":"remomueller",
      "path":"/datasets/shhs.json"
   },
   {  
      "name":"Childhood Adenotonsillectomy Trial",
      "description":"The CHAT is...",
      "slug":"chat",
      "released":true,
      "created_at":"2013-10-31T11:46:21.675-04:00",
      "updated_at":"2018-10-16T10:29:52.632-04:00",
      "creator":"remomueller",
      "path":"/datasets/chat.json"
   },
]
```

## Get Dataset

This endpoint retrieves a specific dataset.

### HTTP Request

`GET https://sleepdata.org/datasets/<SLUG>.json`

### Query Parameters

Parameter | Default | Description
----------|---------|------------
auth_token | `null` | (Optional) Include to access private datasets, using token found at https://sleepdata.org/token.
SLUG | 1 | The SLUG of the dataset to retrieve.

### Curl Example

Get the SHHS dataset.

```shell
curl -i https://sleepdata.org/datasets/shhs.json
```
The above command returns JSON structured like this:

```json
{  
   "name":"Sleep Heart Health Study",
   "description":"The Sleep Heart Health Study (SHHS) is...",
   "slug":"shhs",
   "released":true,
   "created_at":"2013-10-23T13:40:01.590-04:00",
   "updated_at":"2018-10-16T10:29:30.916-04:00",
   "creator":"remomueller"
}
```