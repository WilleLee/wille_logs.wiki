# API

## models

### Thread

| key | value | etc |
| --- | --- | --- |
| _id | string | |
| text | string | |
| tags | Tag[] | |
| book | object | |
| book.title | string | |
| book.author | string | |
| book.page | number | |
| book.createdAt | string | |

### Tag

| key | value | etc |
| --- | --- | --- |
| _id | string | |
| name | string | |

## /api/login

### POST

- To check if it's Wille

#### Request Params

| key | type | etc |
| --- | --- | --- |
| password | string | the exact admin password needed |

#### Response Data

| key | type | etc |
| --- | --- | --- |
| message | string | SUCCESS : "Welcome, Wille 😎"<br/>NO PASSWORD : "Type the password 🤷🏻‍♂️"<br/>WRONG PASSWORD : "Your are not Wille 😡"<br/>UNEXPECTED : "Something went wrong 😢" |
| status | number | |

---

## /api/threads

### GET

- To get existing threads

#### Request Params

| key | type | etc |
| --- | --- | --- |
| tag | string | |

#### Response Data

| key | type | etc |
| --- | --- | --- |
| message | string | |
| status | number | |
| data | Thread[] | |

### POST

- To add a new thread to the database

#### Request Params

| key | type | etc |
| --- | --- | --- |
| text | string | |
| tags | string[] | |
| book | object | |
| book.title | string | |
| book.author | string | |
| book.page | number | |

#### Response Data

| key | type | etc |
| --- | --- | --- |
| message | string | |
| status | number | |

## /api/tags

### GET

- To get exiting tags

#### Request Params

| key | type | etc |
| --- | --- | --- |
| | | |

#### Response Data

| key | type | etc |
| --- | --- | --- |
| message | string | |
| status | number | |
| data | Tag[] | |