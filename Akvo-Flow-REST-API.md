# Introduction

The Akvo Flow REST API is a read-only API that enables an organization/user to use a third party application to request data gathered with Akvo Flow. Being a read-only API means that we currently only support `GET` requests.  

All requests to the API are sent over HTTPS and are accessed via the base URL 

    https://api.akvo.org/flow/orgs/<organization-subdomain>

The organisation sub domain is identified by looking at the dashboard URL for one's organisation.  e.g. if your dashboard URL is `https://myakvo.akvoflow.org`, then the API request base URL would be

    https://api.akvo.org/flow/orgs/myakvo

Following the base URL, we define a number of endpoints that can be queried depending on the required data.  Note that all data is returned from the API in JSON format.

# Request headers
All `GET` requests to the API _require_ the following request headers to be included in order to be considered valid. 

* `User-Agent: ` e.g. curl/7.54.0
* `Accept: application/vnd.akvo.flow.v2+json`
* `Authorization: Bearer <token>`


# Available Endpoints
## Browsing the folder structure. 

At the first entry point into the dashboard, we start by browsing the folder structure.

The URL for accessing the folder structure starts with the root folder

    https://api.akvo.org/flow/orgs/<organization-subdomain>/folders?parentId=<parentId>

e.g. `https://api.akvo.org/flow/orgs/myakvo/folders?parentId=12345`

The root folder, i.e. highest level folder is accessed by `https://api.akvo.org/flow/orgs/myakvo/folders?parentId=0`

An example response from this endpoint is shown below:
```
{
    folders: [
	{
	    id: "123",
	    parentId: "0"
	    name: "A Folder",
	    createdAt: "2017-02-23T03:30:58",
	    modifiedAt: "2017-02-23T03:30:58",
	    foldersUrl: "https://.../folders?parentId=123",
	    surveysUrl: "https://.../surveys?folderId=123",
	}, {
	    id: "321",
	    parentId: "123"
	    name: "Another Folder",
	    createdAt: "2017-02-23T03:30:58",
	    modifiedAt: "2017-02-23T03:30:58",
	    foldersUrl: "https://.../folders?parentId=321",
	    surveysUrl: "https://.../surveys?folderId=321",
	}
    ]
}
```

The top level element is `folders` that is an array of folder objects.  Each folder object has the following properties.

Element | Description | Type
-------- | ------------ | ------------
id | The internal folder `ID` | Long
parentId | the `ID` of the parent of this object.  If the `parentId` is `0` then this folder is located in the root directory of the instance. | Long
name | The name of the folder | String
createdAt | The date of creation of the folder | Date
modifiedAt | The data of last modification of the folder properties | Date
foldersUrl | The URL to browse other folders contained within this folder | String
surveysUrl | The URL to browse surveys contained within this folder | String


## Browsing surveys in a folder

Retrieving survey definitions follows from the list of folders.  When we have the list of folders as indicated in the previous section, each folder object has a `surveysUrl` element that can be used to retrieve the list of surveys within that folder.

The return object from querying such a URL is as follows:

```
{
    surveys: [
	{
	    id: "223"
	    folderId: "123",
	    name: "A Survey",
	    createdAt: "2017-02-23T03:30:58",
	    modifiedAt: "2017-02-23T03:30:58",
	    surveyUrl: "https://.../survey/223",
	}, {
	    id: "221",
	    folderId: "123"
	    name: "Another Survey",
	    createdAt: "2017-02-23T03:30:58",
	    modifiedAt: "2017-02-23T03:30:58",
	    surveyUrl: "https://.../survey/221",
	}
    ]
}
```

The top level is a `surveys` element, that is an array of survey objects, each containing the following items.

Element | Description | Type
-------- | ------------ | ------------
id | The id of the survey | Long
folderId | the id of the folder in which the survey is included | Long
name | the survey name | String
createdAt | The date of creation of the survey | Date
modifiedAt | The data of last modification of the survey properties | Date
surveyUrl | The URL for accessing the complete survey definition of this survey object | String