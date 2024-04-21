# Personally Identifiable Information (PII)

## Get Personally Identifiable Information (PII)

### URL

`GET /api/pii`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textContent|string|Text Content

#### Example
```json
{
  "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released."
}
```

### Success

Response

Parameter | Type | Description
----------| ---- | -----------
result|Object[]|Result Object

Body of `result`

Parameter | Type | Description
----------| ---- | -----------
token|integer|Token number
label|string|Label

```json
{
    {
      "token": 9,
      "label": "B-NAME_STUDENT"
    },
    {
      "token": 10,
      "label": "I-NAME_STUDENT"
    }
}
```

### Fail

Response

`400` Invalid request body

`500` Failed to get PII

# User

## Create a new user

### URL

`POST /api/user/createUser`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

### Success

Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
user|Object|User Object

Body of `user`

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

```json
{
    "message": "Successfully created user",
    "user": {
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
        "firstName": "Pawin",
        "lastName": "Nakvisai"
    }
}
```

### Fail

Response

`400` Invalid request body

`500` Failed to create user

## Get user's full name

### URL

`GET /api/user/:userId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

### Fail
Response

`400` Invalid request body

`404` User not found

## Change user's full name

### URL

`PUT /api/user/changeFullName`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

### Success

Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
user|Object|User Object

Body of `user`

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

```json
{
    "message": "Successfully changed full name",
    "user": {
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
        "firstName": "Pawin",
        "lastName": "Nakvisai"
    }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to change full name

## Delete a user

### URL

`DELETE /api/user/:userId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
}
```

### Success

Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
user|Object|User Object

Body of `user`

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

```json
{
    "message": "Successfully deleted user",
    "user": {
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
        "firstName": "Pawin",
        "lastName": "Nakvisai"
    }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to delete user

# Text

## Create a new text with title

### URL

`POST /api/text/createTextWithTitle`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
textTitle|string|Text Title

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "textTitle": "Design Thinking for innovation"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object|Text Object

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully created text",
  "text": {
        "textId": "4573782c4e4043c292b493d53adf8cb2",
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
        "textTitle": "Design Thinking for innovation",
        "textContent": "",
        "lastEditedOn": "2024-04-21T06:12:11.187Z"
  }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to create text

## Create a new text with content

### URL

`POST /api/text/createTextWithContent`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
textContent|string|Text Content

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released."
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object|Text Object

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully created text",
  "text": {
        "textId": "4573782c4e4043c292b493d53adf8cb2",
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
        "textTitle": "",
        "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
        "lastEditedOn": "2024-04-21T06:12:11.187Z"
  }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to create text

## Get all user's text

### URL

`GET /api/text/getAllTexts/:userId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
textObject|Object[]|Text Object

Body of `textObject`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  {
    "textId": "4573782c4e4043c292b493d53adf8cb2",
    "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
    "textTitle": "Design Thinking for innovation",
    "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
    "lastEditedOn": "2024-04-21T06:12:11.187Z"    
  }
}
```

### Fail
Response

`400` Invalid request body

`404` User not found

## Get a text

### URL

`GET /api/text/getText/:textId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2",
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "textTitle": "Design Thinking for innovation",
  "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
  "lastEditedOn": "2024-04-21T06:12:11.187Z"    
}
```

### Fail
Response

`400` Invalid request body

`404` Text not found

## Edit text title

### URL

`PUT /api/text/editTitle`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
textTitle|string|Text Title

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2",
  "textTitle": "Design Thinking for innovation"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object|Text Object

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully edited title",
  "text": {
        "textId": "4573782c4e4043c292b493d53adf8cb2",
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
        "textTitle": "Design Thinking for innovation",
        "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
        "lastEditedOn": "2024-04-21T06:12:11.187Z"
  }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to edit title

## Edit text content

### URL

`PUT /api/text/editContent`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
textContent|string|Text Content

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2",
  "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released."
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object|Text Object

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully edited content",
  "text": {
        "textId": "4573782c4e4043c292b493d53adf8cb2",
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
        "textTitle": "Design Thinking for innovation",
        "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
        "lastEditedOn": "2024-04-21T06:12:11.187Z"
  }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to edit content

## Delete all user's texts

### URL

`DELETE /api/text/deleteAllTexts/:userId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object[]|Text Objects

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully deleted all texts",
  "text": [
    {
        "textId": "4573782c4e4043c292b493d53adf8cb2",
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
        "textTitle": "Design Thinking for innovation",
        "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
        "lastEditedOn": "2024-04-21T06:12:11.187Z"
    }
  ]
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to delete all texts

## Delete a text

### URL

`DELETE /api/text/deleteText/:textId`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
message|string|Message Status
text|Object|Text Object

Body of `text`

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content
lastEditedOn|DateTime|The string status showing the last time the text was edited

#### Example
```json
{
  "message": "Successfully deleted text",
  "text": {
      "textId": "4573782c4e4043c292b493d53adf8cb2",
      "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
      "textTitle": "Design Thinking for innovation",
      "textContent": "Design Thinking for innovation reflexion-Avril 2021-Nathalie Sylla Challenge & selection The tool I use to help all stakeholders finding their way through the complexity of a project is the mind map. What exactly is a mind map? According to the definition of Buzan T. and Buzan B. (1999, Dessine-moi l'intelligence. Paris: Les Éditions d'Organisation.), the mind map (or heuristic diagram) is a graphic representation technique that follows the natural functioning of the mind and allows the brain's potential to be released.",
      "lastEditedOn": "2024-04-21T06:12:11.187Z"
  }
}
```

### Fail
Response

`400` Invalid request body

`500` Failed to delete text