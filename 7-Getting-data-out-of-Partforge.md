# Getting Data out of PartForge

PartForge organizes Part and Procedure data in a way that  allows you to quickly browse data at all levels of  a product structure. Powerful techniques include using the Parts or Procedures tabs with the Show Procedure Results and Show All Fields checkboxes selected. This lets you see all the fields for a specific part or procedure, which fields are out of range, what procedures have been performed and which ones passed and so on. However, there are times when you need a deeper analysis which requires extracting data from PartForge.

## Exporting to Spreadsheets

The simplest way to get data out of PartForge is to use the Save to Spreadsheet button at the top of both the Parts tab and the Procedures tab. The Save to Spreadsheet button only appears when you have a single type selected in the "Showing:" dropdown.

![image-20210903080000760](images/image-20210903080000760.png)

After clicking Save to Spreadsheet, you get an option to view two different spreadsheets:

![image-20210902080527929](images/image-20210902080527929.png)

* The first link (`ExportCurrentItemVersions.csv`) contains only the most recent version of the Parts you are exporting. So if there are two Parts, you will have two rows.
* The  second link (`ExportAllItemVersions.csv`) contain all past and present version with one version per row.

If you click on a link to open the csv file, there are columns for each of the fields in the Part definitions, but there are also fields from the first level of components in each Part. For the example above, here are some of the columns:

* Dictionary Fields like
  * **Flight Test Complete**: Boolean values as 0 or 1
  * **Altitude Flown**: Float values
  * **Housing Color**: String values (left-hand side of enum option selected)
* Common PartForge System Fields like
  * **Item Serial Number**
  * **Effective Date**
  * **Created On Date**: When the first version of the Part was created.
  * **Created By**: The person's name who created the Part.
  * **Last Change**: Time of most recent change of any kind.
  * **Changed By**: The person's name who change anything.
  * **user_id**: The login name of  Changed By person.
  * **itemobject_id**: The Item Object ID (see [Versions and History](5-Guide-for-Engineers-Definition-Authors#versions-and-history) )
  * **itemversion_id**: The Item Version ID (see [Versions and History](5-Guide-for-Engineers-Definition-Authors#versions-and-history) )
  * **typeversion_id**: The Type Version ID (see the Type Version number explanaion in [The Definition View Page](5-Guide-for-Engineers-Definition-Authors#the-definition-view-page))
* Component Fields like
  * **Camera(to/1)**: This column contains the Serial Number of the camera component. The "to/1" means that the type object ID of the component is 1.
  * **camera(to/1)->Manufacturer Serial Number**: The arrow notation "->" has the component name to the left and the field within that component on the right.
  * **camera(to/1)->Revision**: The Revision dictionary item in the Part pointed to by the camera component.
* Procedure Results (if the Show Procedure Results box was checked) like
  * **Flight Test**: List of Dispositions of the associated Flight Test Procedures. Example: "Pass; Pass".

## The Application Programming Interface (API)

PartForge provides API calls that Python and other programs can use to retrieve [JSON](https://en.wikipedia.org/wiki/JSON) containing most of the viewable content. If your system administrator has enabled open access with `enable_open_api` (see [System Configuration File](3-System-Administration-and-User-Management#system-configuration-file-configphp)), the calls do not require a login. Otherwise, authenticate as described below and send the returned bearer token with your requests. The API is useful for tasks like:

* Performing a deep analysis of existing data in PartForge that involves traversing relationships between Parts.
* Helping an automated test script build a list of valid serial numbers and other values for edit checking user input. You can retrieve a list of all the serial numbers for a given type and use the list to check if the technician entered a valid serial number.
* Having an automated test get it's valid Pass criteria for field values by extracting minimum and maximum values from the PartForge dictionary.
* Preparing a PDF Test books by programatically downloading PDFs of Parts and Procedures.
* Using an automated script to search PartForge for all the required tests needed to ship a product and making sure they all passed.

To use the API calls using the documentation in this section you have to replace `http://[PartForgeBaseUrl]` with the Base URL from your own installation of PartForge. To know what your Base URL is, go to the Parts tab. The Base URL is the part of the address up to just before `/struct/itemlistview`. So, if you want to make the API call `http://[PartForgeBaseUrl]/api/getusers` to get a list of user IDs, replace `/struct/itemlistview` and everything to the right in your address bar with `/api/getusers`.

Some of the calls in the following sections are illustrated with Python 3 examples. In each case, it is assumed that your source file imports the required packages and defines the PartForge base url with the following lines:

```python
from urllib.request import urlopen
import json
_baseURL = 'https://[PartForgeBaseUrl]/'
```

### Authenticate an API Client

To log in without the browser login form, send a JSON `POST` request to `/api/authenticate` with your PartForge `login_id` and password. The endpoint is available whether `enable_open_api` is true or false. Even when open API access is enabled, an external application can use this call to verify that a person has a valid PartForge login and obtain their `login_id`. Use HTTPS except on a local test installation.

```http
POST https://[PartForgeBaseUrl]/api/authenticate
Content-Type: application/json

{"login_id":"your-login-id","password":"your-password"}
```

On success, the response is HTTP 200 with JSON like this:

```json
{"login_id":"your-login-id","access_token":"...","token_type":"Bearer"}
```

Send the token in the `Authorization` header on later API requests, including requests to `/items` and `/types` endpoints:

```http
GET https://[PartForgeBaseUrl]/api/getusers
Authorization: Bearer <access_token>
```

The token is currently the PHP session ID. Keep it secret and do not put it in a URL. It stops working when the session expires or is logged out. Incorrect credentials return HTTP 401. Accounts with a temporary password must change it through the normal browser login flow before using this endpoint. Authentication does not change which API actions your account is allowed to use. When `enable_open_api` is true, API calls remain available without a token.

*Python 3 example:*

```python
from getpass import getpass
from urllib.request import Request, urlopen
import json

credentials = json.dumps({
    'login_id': input('Login ID: '),
    'password': getpass('Password: '),
}).encode('utf-8')
login_request = Request(
    _baseURL + 'api/authenticate',
    data=credentials,
    headers={'Content-Type': 'application/json'},
    method='POST',
)
with urlopen(login_request) as response:
    auth = json.load(response)

request = Request(
    _baseURL + 'api/getusers',
    headers={'Authorization': 'Bearer ' + auth['access_token']},
)
with urlopen(request) as response:
    print(json.load(response))
```


### Get Serial Numbers

Return a list of serial numbers for typeobject_id=35.

```http
http://[PartForgeBaseUrl]/api/getserialnumbers?typeobject_id=35
```

``` javascript
 {"data:{"5931":"1T1330H006","5693":"262011","8775":"IT1413D085","12570":"IT1413D087","8888":"IT1413D090","12571":"IT1421D077","8724":"IT143D088","7621":"LP0909L542","12844":"LP0901L553","7986":"LP0906L577","13669":"LP0908L595","8809":"LP1006L560",
 "10994":"LP1012L534",...},"errormessages":[]}
```

In the response, the key is the `itemobject_id` of the part and the value is the serial number.

*Python 3 Example:*

```python
// check if my serial number is in the system
serialnumbers = json.loads(urlopen(_baseURL + 'api/getserialnumbers?typeobject_id=35').read())['data']

if "LP1K001" in serialnumbers.values():
    print("my serial number exists!")
```

### Get List of Valid Usernames

```http
http://[PartForgeBaseUrl]/api/getusers
```

``` javascript
 ["aj","amontoya","AMYM","anajjar","andreas","andydavy","anna","art","barry","bdant","bernie","bmcelfresh","bob","Brad","bret","cam","chris","cltscript","cmcneely","Cocoy"
 ... ]
```

### Usage Instructions (Help)

```http
http://[PartForgeBaseUrl]/api/help
```

### Get Fully-nested Item Data

These examples get the data items for a Part or Procedure `io/10774`. The resulting json string is nested, so that each Component is also a complete json object. Use `?max_depth=n` query parameter to limit recursion.

```http
http://[PartForgeBaseUrl]/items/objects/10774
```



``` javascript
{"typeversion_id":"145","effective_date":"2014-07-15 10:45:00","itemobject_id":"10774","itemversion_id":"11883","user_id":"48",
 "disposition":"Pass","demo_part":{"typeversion_id":"144","effective_date":"2014-03-18 10:35:00","itemobject_id":"7688",
 "itemversion_id":"8633","user_id":"1","item_serial_number":"DEM001","text_field1":"Text Value",
 "enum_field1":"option1","boolean_field1":true},"measurement_text_field1":"This is the text","measurement_boolean_field1":true}
```

If there are any field errors associated with an object (fields that appear with a red background), then the output will also include the special `field_validation_errors` which consists of a json object containing each of the validation messages.

The value for `attachment` type fields corresponds to a comment Id number that you  will need to retrieve separatelly (example: `http://[PartForgeBaseUrl]/items/comments/12345`).

Here are some alternative formats for the calls:

-   `http://[PartForgeBaseUrl]/items/objects/10774?fmt=nested` is the same as above.
-   `http://[PartForgeBaseUrl]/items/objects/10774?fmt=sheet` for an alternative output using field names that are like the ones in the Save to Spreadsheet buttons. In this format, fields inside components look like "demo_part->Item Serial Number".
-   `http://[PartForgeBaseUrl]/items/objects/10774?fmt=sheet&use_internal_names=1`
    This is another variation on fmt=sheet where the name have the form "demo_part.item_serial_number" instead of "demo_part->Item Serial Number".
-   `http://[PartForgeBaseUrl]/items/objects/10774?fmt=pdf` for the PDF view of the part or procedure.
-   `http://[PartForgeBaseUrl]/items/objects/10774?fmt=pdfnested` for the PDF view of the part or procedure that contains a concatenation of the PDF views of the entire subcomponent tree. It includes a table of contents for the first page.
-   `http://[PartForgeBaseUrl]/items/objects/10774?max_depth=0` returns only fields from the current level (components are not expanded).
-   `http://[PartForgeBaseUrl]/items/versions/11883` this (as well as all the above combinations) will return the item using the iv (item version) number instead of the io (item object) number. This is useful for referring to versions of an item that are not the current version.

### Get Fully-nested Type Definition Data

These examples get the Definition information for a Part or Procedure `to/128`. The resulting json string is nested, so that each component is also a complete json object. Use `?max_depth=n` query parameter to increase recursion depth (default is 0).

```http
http://[PartForgeBaseUrl]/types/objects/128
```

``` javascript
 {"typeversion_id":"749","typeobject_id":"128","type_part_number":"_DEMOPART","type_description":"Demo Part",
 "effective_date":"2015-03-25 10:48:00","user_id":"65","login_id":"jterry","record_created":"2015-03-25 10:50:14",
 "modified_by_user_id":"1","record_modified":"2015-05-07 08:20:33","type_category_name":"Part",
 "serial_number_format":{"serial_number_format":"DEM###","serial_number_check_regex":"","serial_number_parse_regex":"",
   "serial_number_caption":"","serial_number_type":"3"},
 "dictionary":{
   "boolean_field1":{"type":"boolean","featured":"0","required":"0","caption":"Boolean Field1"},
   "enum_field1":{"type":"enum","featured":"0","options":{"option1":"Option 1 Description","option2":"Option 2 Description"},"required":"0","caption":"Enum Field1"},
   "magnet_resistance_at_10k":{"type":"float","caption":"Magnetoresistance at 10K","subcaption":"&Delta;R<sub>th<\/sub>\/&Delta;B<sub>z<\/sub>","featured":"0","required":"0"},
   "test_float":{"type":"float","caption":"testing_float","featured":"0","required":"0","minimum":"0","maximum":"5.0e-7","units":"Somethings"},
   "test_float2":{"type":"float","caption":"enter 0","featured":"0","required":"0","minimum":"0","maximum":"0","units":"psi"},
   "text_field1":{"type":"varchar","featured":"0","len":"32","required":"0","caption":"Text Field1"}},
 "layout":[{"type":"columns","columns":[{"name":"text_field1"},{"name":"enum_field1"}]},
   {"type":"columns","columns":[{"name":"boolean_field1"},{"name":"magnet_resistance_at_10k"}]},
   {"type":"columns","columns":[{"name":"test_float"}]},
   {"type":"columns","columns":[{"name":"test_float2"}]}]}
```

Here are some alternative formats:

-   `http://[PartForgeBaseUrl]/types/objects/128?fmt=nested` is the same as above.
-   `http://[PartForgeBaseUrl]/types/objects/128?fmt=pdf` for the PDF view of the Definition sheet.
-   `http://[PartForgeBaseUrl]/types/objects/128?fmt=pdf&show_linked_procedures=1` PDF Definition sheet with the Definition sheets for all the linked Procedures appended.
-   `http://[PartForgeBaseUrl]/types/objects/128?max_depth=3` drill in to three levels of the Components.
-   `http://[PartForgeBaseUrl]/types/objects/128?max_depth=3&show_linked_procedures=1` This is the same as the json output with the addition of an element called "linked_procedures" which includes all the Definition information for each of the linked Procedures. This example contains the same basic information as the `fmt=pdf&show_linked_procedures=1` case above.
-   `http://[PartForgeBaseUrl]/types/versions/749` This (as well as all the above combinations) will return the Definition information using the version number (tv number) instead of the most recent version. This is useful for referring to versions of a Definition that are not the current version.

If you don't have either the `typeobject_id` or `typeversion_id`, you can get them using calls like the following:

* `http://[PartForgeBaseUrl]/types/objects/` returns a list of all `typeobject_id`s in the system.
* `http://[PartForgeBaseUrl]/types/objects?part_number=MYPARTNUMBER` returns the `typeobject_id` given the part number. Using a wild card like ` MYPARTN%` will return a list of all `typeobject_id`s starting with `MYPARTN`.
* If you want versions of the definitions, then `http://[PartForgeBaseUrl]/types/versions/?part_number=MYPARTNUMBER` returns all `typeversion_id`s associated with this part number.
* `http://[PartForgeBaseUrl]/types/versions/?typeobject_id=128` returns of list of `typeversion_id`s for this given`typeobject_id`.

### Get PDF Version of Item Page

This fetches the pdf version of the item page for the specified itemobject ID.

```http
http://[PartForgeBaseUrl]/items/objects/10774?fmt=pdf
```

### Get All Items of a Certain Type (most recent version)

This returns a list of all items of the given `typeobject_id` (129).

```http
http://[PartForgeBaseUrl]/items/objects?typeobject_id=129
```

``` javascript
{"itemobject_ids":["10774","10858","11996"]}
```

You can have this query return the full nested field data dictionaries instead of just the itemobject_ids using the get_objects=1 parameter:

```http
http://[PartForgeBaseUrl]/items/objects?typeobject_id=129&get_objects=1
```

```javascript
{"itemobjects":[{"typeversion_id":"145","effective_date":"2014-07-15 10:45:00","record_created":"2014-07-15 11:12:54",
   "itemobject_id":"10774","itemversion_id":"11883", ... },
   {"typeversion_id":"145", ... }, ...]}
```

You can also specify max_depth (example:
`http://[PartForgeBaseUrl]/items/objects?typeobject_id=129&get_objects=1&max_depth=0`) to return, say, only the top level of items in the return set. This is faster if you don't need subcomponent fields from all the components.

### Get All Versions of a Certain Type, or a Specified Item

To return all version of an item or a specified type, you can use the `/items/versions?` query. For example, the following returns a list of all versions of the given typeobject_id (129).

```http
http://[PartForgeBaseUrl]/items/versions?typeobject_id=129
```

```javascript
{"itemversion_ids":["11883","11971","13202","16453","22896","22952","22953","22954","22961","79402","55233",
   "79404","81113","82425","82546","82547","82548","82549","82571","82574","88749","88751"]}
```

As with the `items/objects?` interface, you can have this query return the full nested item information using the `get_objects=1` parameter.

Here are a number of variations:

-   `http://[PartForgeBaseUrl]/items/versions?typeobject_id=129&get_objects=1` will return all the nested version of `itemobject_id=129`.
-   `http://[PartForgeBaseUrl]/items/versions?typeobject_id=129&get_objects=1&max_depth=0` will return only the top level item data for each version. (faster)
-   `http://[PartForgeBaseUrl]/items/versions?typeobject_id=129&has_an_itemobject_id=12001` will return all the Procedures of type 129 that are attached to the part given by the `has_an_itemobject_id=12001` parameter. (this is like the corresponding `items/objects` query)
-   `http://[PartForgeBaseUrl]/items/versions?itemobject_id=12001` will return versions of the specified `itemobject_id`. (use if you only care about versions of a specific part.)
-   `http://[PartForgeBaseUrl]/items/versions?typeversion_id=145` will return item versions having the exact VERSION of a TYPE. (rare)

### Get All Items of a Certain Type Attached to a Specific Item

Same as above, except restrict the list to those that reference (have the component) identified by the `itemobject_id` of 7688. This might be used to find all of a certain procedure type for a given part. Note that these ids are returned in order of effective_date. So the last one is the most recent.

```http
http://[PartForgeBaseUrl]/items/objects?typeobject_id=129&has_an_itemobject_id=7688
```

``` javascript
 {"itemobject_ids":["10774"]}
```

### Get The Latest Procedure of a specific type attached to a specific Serial Number

Combining some of the queries above, you can find the latest test result (a specific number, say) given a specific Serial Number. Follow these steps:

1. Get a list of all Serial Numbers (`http://[PartForgeBaseUrl]/api/getserialnumbers?typeobject_id=267`). This returns a list of all itemobject_ids and the corresponding serial number. You can present this list to a user to pick an existing serial number.
2. Once you have the `itemobject_id`, you can get all the Procedures of a specific `typeobject_id` that are associated with the specific `itemobject_id` you got in the previous step (`http://[PartForgeBaseUrl]/items/objects?typeobject_id=272&has_an_itemobject_id=41282`). This returns a list of itemobject_ids for the Procedures of that type. This list is returned in order of effective_date. So you can just extract the last one in the list.
3. Call `http://[PartForgeBaseUrl]/items/objects/41502` to get all the fields including the value you want.

### Get All Comments for a Specific ItemObject Id (or TypeObject Id)

Get a list of all the comments attached to a specific `itemobject_id`. You can either obtain a simple list of comment_ids or get an array of the full comment information, including document_ids.

```http
http://[PartForgeBaseUrl]/items/comments?itemobject_id=20902
```

``` javascript
 {"comment_ids":["11920"]}
```

```http
http://[PartForgeBaseUrl]/items/comments?itemobject_id=20902&get_info=1
```

``` javascript
 {"comments":[{"comment_id":"11920","user_id":"82","proxy_user_id":"-1","itemobject_id":"20902",
  "record_created":"2015-02-19 11:54:37","comment_text":"[AUTOPOSTED]: Automated analysis result: Pass",
  "comment_added":"2015-02-19 11:54:37","document_ids":[17946,17947],"login_id":"lsaucedo","proxy_login_id":null}]}
```

If you don't use the `get_info=1` option, you can return individual comments one at a time with this:

```http
http://[PartForgeBaseUrl]/items/comments/11920
```

If you want to get all comments for a Type, you can use

```http
http://[PartForgeBaseUrl]/items/comments?typeobject_id=112&get_info=1
```

By default, these queries each return comments that appear in the [Timeline (Right Panel)](4-Guide-for-Technician-Users#timeline-right-panel) on the Part View Page. If you want to return the comments and attachments associated with `attachment` type fields, add the parameter `is_fieldcomment=1`. You can limit this to the name of a specific attachment field with the parameter `field_name=MYFIELDNAME`.

### Get All Documents for a Specific ItemObject Id

Get a list of all the documents attached to comments for a specific itemobject_id. You can either obtain a simple list of document_ids or get the full directory information for each document. This is useful in preparation for locating and downloading one or more documents.

```http
http://[PartForgeBaseUrl]/items/documents?itemobject_id=20902
```

``` javascript
 {"document_ids":["17947","17946"]}
```

```http
http://[PartForgeBaseUrl]/items/documents?itemobject_id=20902&get_info=1
```

``` javascript
 {"documents":[{"document_id":"17947","comment_id":"11920","filename":"1._Cold_Flow.png","thumb_exists":"1","size":"59514",
 "mime_type":"application\/octet-stream","date_added":"2015-02-19 11:54:37","user_id":"82","login_id":"lsaucedo"},
 {"document_id":"17946","comment_id":"11920","filename":"ImpedanceFlowTest_D096_DCC080_20150219-103207.dat","thumb_exists":"0",
 "size":"435568","mime_type":"application\/octet-stream","date_added":"2015-02-19 11:54:37","user_id":"82","login_id":"lsaucedo"}]}
```

Once you have a list of document_ids, you can then download each of these documents using the following:

```http
http://[PartForgeBaseUrl]/items/documents/17947
```

As with the  `/items/comments` interface, you can return the documents associated with `attachment` type fields by adding the parameter `is_fieldcomment=1` and also limit the query to the name of a specific attachment fields with the parameter `field_name=MYFIELDNAME`.

### Get Recent System Activity (Change Log)

This returns a list of changes made by users. This includes all edits made by all users.

Return all changes made by the user (as user_id):

```http
http://[PartForgeBaseUrl]/api/getactivity?user_id=1
```

Return all changes made by the user (as login_id):

```http
http://[PartForgeBaseUrl]/api/getactivity?login_id=randy
```

Return all changes made by the user over the past week:

```http
http://[PartForgeBaseUrl]/api/getactivity?login_id=randy&from=-1week&to=now
```

Return the most recent 10 changes in the whole system:

```http
http://[PartForgeBaseUrl]/api/getactivity?limit=10
```

Return all changes made to typeobject_id during the year 2016:

```http
http://[PartForgeBaseUrl]/api/getactivity?typeobject_id=53&from=2016-01-01&to=2016-12-31
```

Return all changes made to the specific part:

```http
http://[PartForgeBaseUrl]/api/getactivity?itemobject_id=45948&
```

Return only changes of the specified type where a new item was created or deleted (change codes = AIO, DIO) :

```http
http://[PartForgeBaseUrl]/api/getactivity?typeobject_id=1194&change_code=AIO,DIO
```

For a complete list of change codes, enter this:

```http
http://[PartForgeBaseUrl]/api/getactivity?change_code=?
```

Note: Including multiple parameters at the same time narrows the search to return only results where all of the search parameters match. Also, you can use comma-separated values for itemobject_id, typeobject_id, user_id, and login_id to include results from all the these values.

