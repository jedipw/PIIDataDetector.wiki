# API Documentation

## Create a new user

### URL

`POST /api/createUser`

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

`200` Successfully created the user

### Fail
Response

`400` Fail to create the user