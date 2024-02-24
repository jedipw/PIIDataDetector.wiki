# API Documentation

## User

### Create a new user

#### URL

`POST /api/user/createUser`

#### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

##### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

#### Success
Response

`200` Successfully created the user

#### Fail
Response

`400` Fail to create the user

***

### Get user's full name

#### URL

`GET /api/user/getFullName`

#### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID

##### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2"
}
```

#### Success
Response

Parameter | Type | Description
----------| ---- | -----------
firstName|string|First Name
lastName|string|Last Name

##### Example
```json
{
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

#### Fail
Response

`404` User not found

***

### Change user's full name

#### URL

`PUT /api/user/changeFullName`

#### Request Body

Parameter | Type | Description
----------| ---- | -----------
userId|string|User ID
firstName|string|First Name
lastName|string|Last Name

##### Example
```json
{
  "userId": "M1HbGuj5olMh7IGSUxsRbZvjtWQ2",
  "firstName": "Pawin",
  "lastName": "Nakvisai"
}
```

#### Success
Response

`200` Successfully change the full name

#### Fail
Response

`400` Fail to change the full name

***