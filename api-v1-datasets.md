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

The above commands return JSON structured like this:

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

## Get All Dataset Files in Path

This endpoint retrieves dataset file.

### HTTP Request

`GET https://sleepdata.org/api/v1/datasets/<SLUG>/files.json`

### Query Parameters

Parameter | Default | Description
----------|---------|------------
auth_token | `null` | (Optional) Include to access private datasets, using token found at https://sleepdata.org/token.
path | `null` | Specify the folder to list current dataset files and folders.
SLUG | 1 | The SLUG of the dataset to retrieve.

### Curl Example

List files and folders in the SHHS dataset root folder.

```shell
curl -i https://sleepdata.org/datasets/shhs/files.json
```
The above command returns JSON structured like this:

```json
[  
   {  
      "dataset":"shhs",
      "full_path":"biostatistics-with-r",
      "folder":"",
      "file_name":"biostatistics-with-r",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets",
      "folder":"",
      "file_name":"datasets",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"documentation",
      "folder":"",
      "file_name":"documentation",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"forms",
      "folder":"",
      "file_name":"forms",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"polysomnography",
      "folder":"",
      "file_name":"polysomnography",
      "is_file":false,
      "file_size":4096,
      "file_checksum_md5":null,
      "archived":false
   }
]
```

List files and folder in the SHHS datasets folder.

```shell
curl -i https://sleepdata.org/api/v1/datasets/shhs/files.json?path=datasets
```

The above command returns JSON structured like this:

```json
[  
   {  
      "dataset":"shhs",
      "full_path":"datasets/archive",
      "folder":"datasets/",
      "file_name":"archive",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/eeg-spectral-analysis",
      "folder":"datasets/",
      "file_name":"eeg-spectral-analysis",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/hrv-analysis",
      "folder":"datasets/",
      "file_name":"hrv-analysis",
      "is_file":false,
      "file_size":0,
      "file_checksum_md5":null,
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/CHANGELOG.md",
      "folder":"datasets/",
      "file_name":"CHANGELOG.md",
      "is_file":true,
      "file_size":10175,
      "file_checksum_md5":"1432504de974e712e1cd7d99038bdfd5",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/KNOWNISSUES.md",
      "folder":"datasets/",
      "file_name":"KNOWNISSUES.md",
      "is_file":true,
      "file_size":11284,
      "file_checksum_md5":"c53ea822afa2e78ba601da508562775d",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs1-dataset-0.13.0.csv",
      "folder":"datasets/",
      "file_name":"shhs1-dataset-0.13.0.csv",
      "is_file":true,
      "file_size":24305606,
      "file_checksum_md5":"212cf854c1e04ce6d75cb6580917e3a9",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs2-dataset-0.13.0.csv",
      "folder":"datasets/",
      "file_name":"shhs2-dataset-0.13.0.csv",
      "is_file":true,
      "file_size":11897377,
      "file_checksum_md5":"21807d854010f036fd0d4f006eeed49d",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-cvd-events-dataset-0.13.0.csv",
      "folder":"datasets/",
      "file_name":"shhs-cvd-events-dataset-0.13.0.csv",
      "is_file":true,
      "file_size":125987,
      "file_checksum_md5":"b761bd571ffacd6d7149c6d2a821f3b2",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-cvd-summary-dataset-0.13.0.csv",
      "folder":"datasets/",
      "file_name":"shhs-cvd-summary-dataset-0.13.0.csv",
      "is_file":true,
      "file_size":475265,
      "file_checksum_md5":"f4a7b31899cc74c92ed72c52178783b3",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-data-dictionary-0.13.1-domains.csv",
      "folder":"datasets/",
      "file_name":"shhs-data-dictionary-0.13.1-domains.csv",
      "is_file":true,
      "file_size":10446,
      "file_checksum_md5":"8f5ff7fa6034cd5a3de22fbf02e71f06",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-data-dictionary-0.13.1-forms.csv",
      "folder":"datasets/",
      "file_name":"shhs-data-dictionary-0.13.1-forms.csv",
      "is_file":true,
      "file_size":2686,
      "file_checksum_md5":"743aa37a51306250ff9943de4e50aa41",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-data-dictionary-0.13.1-variables.csv",
      "folder":"datasets/",
      "file_name":"shhs-data-dictionary-0.13.1-variables.csv",
      "is_file":true,
      "file_size":490275,
      "file_checksum_md5":"3eac09ee74a1a92ca47f0ed504a088d5",
      "archived":false
   },
   {  
      "dataset":"shhs",
      "full_path":"datasets/shhs-interim-followup-dataset-0.13.0.csv",
      "folder":"datasets/",
      "file_name":"shhs-interim-followup-dataset-0.13.0.csv",
      "is_file":true,
      "file_size":1258624,
      "file_checksum_md5":"70c3b360f1feead16298846cf5ece536",
      "archived":false
   }
]
```
