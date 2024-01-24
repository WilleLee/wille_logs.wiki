# API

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