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