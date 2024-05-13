# Personally Identifiable Information (PII)

## Get Personally Identifiable Information (PII)

### URL

`GET /pii`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
text|string|Text Content

#### Example
```json
{
  "text": "Hello. My name is Pawin Nakvisai."
}
```

### Success

Response

Parameter | Type | Description
----------| ---- | -----------
data|Object|Data after adding the tokens and trailing whitespaces parameters
prediction|Object|Predicted PII Data

```json
{
   "data": {
      "document": 0,
      "full_text": "Hello. My name is Pawin Nakvisai.",
      "tokens": [
         "Hello",
         ".",
         "My",
         "name",
         "is",
         "Pawin",
         "Nakvisai",
         "."
      ],
      "trailing_whitespace": [
         false,
         true,
         true,
         true,
         true,
         true,
         false,
         false
      ]
   },
   "prediction": {
      "document": {
         "0": 0,
         "1": 0
      },
      "token": {
         "0": 5,
         "1": 6
      },
      "label": {
         "0": "B-NAME_STUDENT",
         "1": "I-NAME_STUDENT"
      },
      "token_str": {
         "0": "Pawin",
         "1": "Nakvisai"
      },
      "row_id": {
         "0": 0,
         "1": 1
      }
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
email|string|Email

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai",
  "email": "pawinnak2@gmail.com"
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
email|string|Email

```json
{
    "message": "Successfully created user",
    "user": {
        "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
        "firstName": "Pawin",
        "lastName": "Nakvisai",
        "email": "pawinnak2@gmail.com"
    }
}
```

### Fail

Response

`400` Invalid request body

`500` Failed to create user

## Get user's detail

### URL

`GET /api/user/:email`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
email|string|Email

#### Example
```json
{
  "email": "pawinnak2@gmail.com"
}
```

### Success
Response

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name
email|string|Email

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
  "email": "pawinnak2@gmail.com"
}
```

### Fail
Response

`400` Invalid request body

`404` User not found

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

## Create a new text with title and content

### URL

`POST /api/text/createTextWithTitleAndContent`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
textTitle|string|Text Title
textContent|string|Text Content

#### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "textTitle": "Design Thinking for innovation",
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
        "textTitle": "Design Thinking for innovation",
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
texts|Object[]|Text Object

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
    "texts": [
        {
            "textId": "7241faef-dd56-46ba-96c1-d03fc50f86e2",
            "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
            "textTitle": "",
            "textContent": "Test",
            "lastEditedOn": "2024-04-21T06:12:11.187Z"
        },
        {
            "textId": "7241faef-dd56-46ba-96c1-d03fc50f86e2",
            "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
            "textTitle": "Test",
            "textContent": "",
            "lastEditedOn": "2024-04-21T06:12:11.187Z"
        }
    ]
}
```

### Fail
Response

`400` Invalid request body

`404` User not found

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

## Edit text title and content

### URL

`PUT /api/text/editTitleAndContent`

### Request Body

Parameter | Type | Description
----------| ---- | -----------
textId|string|Text ID
textTitle|string|Text Title
textContent|string|Text Content

#### Example
```json
{
  "textId": "4573782c4e4043c292b493d53adf8cb2",
  "textTitle": "Design Thinking for innovation"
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

`500` Failed to edit title and content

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