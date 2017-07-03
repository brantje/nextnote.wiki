## Get all notes

* **Status**: Draft
* **Method**: GET
* **Route**: /notes
* **Parameters**: 
  * **exclude** (since 0.5): fields which should be excluded, seperated with a comma e.g.: **?exclude=content,title**
* **Returns**:
```js
[
    {
        "id": 76,
        "modified": 1376753464,
        "title": "New note"
        "content": "New note\n and something more",
    }, // etc
]
```

## Get a note

* **Status**: Draft
* **Method**: GET
* **Route**: /notes/{noteId}
* **Parameters**: 
  * **exclude** (since 0.6): fields which should be excluded, seperated with a comma e.g.: **?exclude=content,title**
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**:
```js
{
    "id": 76,
    "modified": 1376753464,
    "title": "New note"
    "content": "New note\n and something more",
}
```


## Create a note
Creates a new note and returns the note. The title is generated from the first line of the content. If no content is passed, a translated string **New note** will be returned as title

* **Status**: Draft
* **Method**: POST
* **Route**: /notes
* **Parameters**: 
```js
{
    "content": "New content"
}
```
* **Returns**:
```js
{
    "id": 76,
    "content": "",
    "modified": 1376753464,
    "title": ""
}
```

## Update a note
Updates a note with the id noteId. Always update your app with the returned title because the title can be renamed if there are collisions on the server. The title is generated from the first line of the content. If no content is passed, a translated string **New note** will be returned as title

* **Status**: Draft
* **Method**: PUT
* **Route**: /notes/{noteId}
* **Parameters**: 
```js
{
    "content": "New content",
}
```
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**: 
```js
{
    "id": 76,
    "content": "New content",
    "modified": 1376753464,
    "title": "New title"
}
```



## Delete a note
Deletes a note with the id noteId

* **Status**: Draft
* **Method**: DELETE
* **Route**: /notes/{noteId}
* **Parameters**: none
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**: nothing