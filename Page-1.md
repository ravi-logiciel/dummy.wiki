### Job Progress Web API Specifications.
This document is to keep specifications of the Job Progress Web API

**Endpoint:** www.jobprogress.com/api/v1

1. **[Subscriber](#user-content-subscriber)**
    1. **[Add Subscriber](#user-content-add-subscriber)**
2. **[Company](#user-content-company)**
    1. **[Company User](#user-content-company-user)**
        1. **[Add User](#user-content-add-user)**
    2. **[Add company note](#user-content-add-company-note)**
    3. **[List company notes](#user-content-list-company-notes)**
    4. **[Get Company States](#user-content-get-company-states)**
    5. **[Social Media](#user-content-social-media)**
        1. **[Social Media Connect](#user-content-social-media-connect)**
        2. **[Social Media Linkedin Connect](#user-content-social-media-linkedin-connect)**
        
3. **[Account Managers](#user-content-account-managers)**
    1. **[Add Account Manager](#user-content-add-account-manager)**
    2. **[Update Account Manager](#user-content-update-account-manager)**
    3. **[Account Managers List](#user-content-account-managers-list)**
    4. **[Account Manager Activate Or Deactivate](#user-content-account-manager-activate-or-deactivate)** 
4. **[Countries list](#user-content-countries-list)**

### Subscriber
#### Add Subscriber
Create new subscriber in the system. Expects company information and admin user (subscriber information) to be passed in and an array of trades which subscriber deals in.

##### Access
Super Admin
##### Endpoint
POST - /subscribe
##### Request Params


#### Company Users
##### Add User
##### Endpoint
Post- /company/users
##### Headers
| Name | Value
--- | --- |
| company-scope | Company id
##### Request Params
| Name | Value
--- | --- |
| **first_name** | First name of user
| **additional_phone** | Array of additional phone numbers
##### Response Params
```javascript
{
    “message”: “User registered successfully.”,
    “status”: 200
}     
```
---
##### Add Standard User
##### Endpoint
Post- /company/users/standard
##### Headers
| Name | Value
--- | --- |
| **company-scope** | Company id
##### Request Params
| Name | Value
--- | --- |
| **first_name** | First name of user
| **last_name** | Last name of user
| **position** | Position of user (string)
| **address** | Address of user
| **address_line_1** | Second address of user
| **city** | City name 
| **state_id** | Id associate to state
| **zip** | Zip code
| **country_id** | Id associate to country
| **Phone** | Phome number
| **Email** | Email address (use as username)
| **password** | Password for login
| **password_confirmation** | Password for confirmation
| **send_mail** | Send mail after account creation ( bool 1 or 0 )
| **additional_phone** | Array of additional phone numbers
##### Response Params
```javascript
{
    “message”: “User registered successfully.”,
    “user”: {
         "id": 2,
        "first_name": "Pattie",
        "last_name": "King",
        "email": "von.joyce@yahoo.com",
        "company_id": 1,
        "company": "Murazik and Sons",
        "admin_privilege": false,
        "group": {
            "id": 2,
            "name": "admin"
        },
        "departments": [],
        "profile": {
            "id": 1,
            "user_id": 2,
            "phone": null,
            "address": "7204 Filiberto Throughway\nPort Orabury, TX 52003-1056",
            "address_line_1": null,
            "city": "North Estevanborough",
            "state_id": 29,
            "state": "New Hampshire",
            "country_id": 1,
            "country": "United States",
            "zip": "58217-3058",
            "position": "Fugit fuga molestiae tenetur qui."
    },
“status”: 200
        }
      }     
```
##### Edit User
##### Endpoint
Put- /company/users{id}
##### Request Params
| Name | Value
--- | --- |
| **first_name** | First name of user

| **password_confirmation** | Password for confirmation
| **send_mail** | Send mail after account creation ( bool 1 or 0 )
| **admin_privilege** | User will have admin privilege (bool)
| **additional_phone** | Array of additional phone numbers

##### Response Params
---
##### List Users
Return list of all users
##### Endpoint
Get - /company/users
##### Request Params
| Name | Value
--- | --- |
| **Includes** | Array of keys :- **profile** – To  get user’s profile data **google_client** – To get connected google account **company_details** - To get user's Company details
##### sorting:-
| Name | Value
--- | --- |
| Id | By id
| **first_name** | By User first_name
| **email** | By email
| **profile.phone** | By phone number
| **created_at** | By created date
| **group_id** | By type or group type
##### searching:-
| Name | Value
--- | --- |
| **keyword** | User name
##### Response Params
```javascript
{
    "data": [
        {
            "id": 2,
            "first_name": "Pattie",
            "last_name": "King",
            "email": "von.joyce@yahoo.com",
            "company_id": 1,
            "company": "Murazik and Sons",
            "admin_privilege": false,
            "group": {
                "id": 2,
                "name": "admin"
            },
            "departments": [],
    "added_date": "2014-12-10 04:57:27"
        },
        {
            "id": 28,
            "first_name": "ajay",
            "last_name": "aggarwal",
            "email": "ajaytesta@g.com",
            "company_id": 1,
            "company": "Murazik and Sons",
            "admin_privilege": false,
            "group": {
                "id": 3,
                "name": "standard"
            },
            "departments": [
                {
                    "id": 1,
                    "name": "Sales & Marketing",
                    "pivot": {
                        "user_id": 28,
                        "department_id": 1
                    }
                }
            ]
        }
    ],
    "meta": {
        "pagination": {
            "total": 2,
            "count": 2,
            "per_page": 3,
            "current_page": 1,
            "total_pages": 1,
            "links": []
        }
    },
    "status": 200
}
```
##### View User
##### Endpoint
Get - /company/users/{id}
##### Headers
| Name | Value
--- | --- |
| company-scope | Company id (required)
##### Request Params
| Name | Value
--- | --- |
| **includes** | Array of keys :- **profile** – To  get user’s profile data
##### Response Params
```javascript
{
    "data": {
        "id": 2,
        "first_name": "Pattie",
        "last_name": "King",
        "email": "von.joyce@yahoo.com",
        "company_id": 1,
        "company": "Murazik and Sons",
        "admin_privilege": false,
        "group": {
            "id": 2,
            "name": "admin"
        },
        "departments": [],
        "added_date": "2014-12-10 04:57:27",
        
    },
    "status": 200
}
```
---
##### Upload Profile Pic
##### Endpoint
Post - /company/users/profile_pic 
##### Request Params
| Name | Value
--- | --- |
| **image** | Image for logo 
| **user_id** | Id associate to user
##### Response Params
```javascript
{
    "data": {
        "profile_pic": "http://localhost/jp_web_api/public/uploads/company/users/2_profile_pic.jpg"
    },
    "status": 200
}
```
---
##### Delete Profile Pic
##### Endpoint
Delete - /company/users/profile_pic 
##### Request Params
| Name | Value
--- | --- |
| **user_id** | (required) Id associate to user
##### Response Params

##### Labour Activate Or Deactivate
###### Endpoint
Post -/labours/activate
##### Request Params
| Name | Value
--- | --- |
| **labour_ids** | Required, array of labour ids
| **is_active** | bool value [0 or 1]
##### User Activate Or Deactivate
###### Endpoint
Post -/company/users/active 
##### Request Params
| Name | Value
--- | --- |
| **user_id** | Required 
| **active_status** | bool value [0 or 1]

##### User Daily Plans Count
###### Endpoint
Get -/company/users/daily_plans_count

#### Change Role
###### Endpoint
Put -/company/users/{id}/group
##### Request Params
| Name | Value
--- | --- |
| **group_id** | (required)
#### Forgot password
###### Endpoint
Post -/forget_password
##### Request Params
| Name | Value
--- | --- |
| **url** | (required)
| **email** | (required,email)
##### Response Params
```javascript
{
  "message": "An email has been sent your registered email address to reset your account password. Please follow the instructions.",
  "status": 200
}
```
#### Reset Password
#### Endpoint
Post -/reset_password
##### Request Params
| Name | Value
--- | --- |
| **password** | password
| **password_confirmation** | confirm password
| **token** | token
| **email** | email

#### Add Or Update Signature
#### Endpoint
Post -/users/signature
##### Request Params
| Name | Value
--- | --- |
| **user_id** | (required) User id
| **signature** | (required) Signature String

#### Get Signatures
#### Endpoint
Get -/users/signature
##### Request Params
| Name | Value
--- | --- |
| **user_ids** | (required) User ids

#### Get Users Listing
#### Endpoint
Get -/company/users/all

#### Add company note
##### Endpoint
Post - /company/notes
### Headers
| Name | Value
 --- | --- |
| **company-scope** | Company id (required)
##### Request Params
| Name | Value
 --- | --- |
| **notes** | Text (required)
##### Response Params
```javascript
{
    "message": "Company note added successfully",
    "data": {
        "company_id": "1",
        "note": "abc",
        "updated_at": "2014-12-09 05:37:01",
        "created_at": "2014-12-09 05:37:01",
        "id": 21
    }
}
```
### List company notes
##### Endpoint
Get - /company/notes
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Id associate to company (required)
##### Response Params
```javascript
{
    "data": [
        {
            "id": 9,
            "company_id": 1,
            "note": "bfaudf9uad",
            "created_at": "2014-11-29 06:03:06",
            "updated_at": "2014-11-29 06:03:06"
        },
        {
            "id": 10,
            "company_id": 1,
            "note": "bfaudf9uad",
            "created_at": "2014-11-29 06:03:40",
            "updated_at": "2014-11-29 06:03:40"
        }
    ],
    "status": 200
}
```
---
### Upload Company logo
##### Endpoint
Post - /company/logo
##### Header
| Name | Value
--- | --- |
| **company-scope** | Company id 
##### Request Params
| Name | Value
--- | --- |
| **logo** | Image for logo
##### Response Params
```javascript
{
    "data": {
        "logo": "http://localhost/jp_web_api/public/uploads/company/logos/1_logo.jpg"
    },
    "status": 200
}
```
### Companies Trades list

##### Endpoint
Get- /company/trades
##### Request Params 
| Name | Value
--- | --- |
| **includes** | Array of options [ 'templates_count', 'third_party_tools_count','jobs_count']

##### Headers
| Name | Value
--- | --- |
| **company-scope** | Company id
##### Response Params
```javascript
{
    "data": [
        {
            "id": 1,
            "name": "CARPENTRY",
            "pivot": {
                "company_id": 1,
                "trade_id": 1
            }
        },
        {
            "id": 2,
            "name": "ELECTRICIAN",
            "pivot": {
                "company_id": 1,
                "trade_id": 2
            }
        },
],
    "status": 200
}
```
---

##### Company Setup Actions List
##### Endpoint
Get- /company/setup_actions/{company_id}

##### Company States Save
##### Endpoint
Post- /company/states
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Company id
| **company_country** | Country id
| **states[]** | states ids e.g, [1,2]

##### Get Company States
##### Endpoint
Get- /company/states

#### Social Media
##### Social Media Connect
##### Access
Admin Only
##### Endpoint
Post- /social_media/connect
##### Request Params
| Name | Value
--- | --- |
| **network** |(required) network name like facebook,twitter,linkedin.
| **token** |(required,array)Array of keys :- client_token - network oauth token,access token. client_secret - access token secret, refresh token
##### Response Params
```javascript
{
  "message": "Company network saved successfully.",
  "network": "linkedin"
}
```
##### Social Media Linkedin Connect
##### Access
Admin Only
##### Endpoint
Post- /social/linkedin_connect


##### Social Media share
##### Endpoint
Post- /social_media/share
##### Request Params
| Name | Value
--- | --- |
| **network** |(required) network names like facebook|twitter|linkedin.( twitter|linkedin|facebook(for all))
| **message** |(required) Any Message
| **attachments[]** | Array of arrays :- [ **type : type of attachment (resource), value : id** ]

##### Response Params
```javascript
{
  "message": "Job successfully share on linkedin and twitter and Facebook Networks.",
  "status": 200
}
```
##### Social Media Disconnect
##### Access
Admin Only
##### Endpoint
Delete- /social_media/{network}/disconnect
##### Response Parama
```javascript
{
  "message": "Company successfully disconnected to linkedin network.",
}
```

##### Social Media connects list

Get- /social_media/networks
##### Response Parama
```javascript
{
  "data": [
    {
      "id": 5,
      "network": "facebook",
      "is_connected": true,
      "network_meta": {
        "data": [
          {
            "id": "792685144177180",
            "name": "Test Page"
          },
          {
            "id": "1632601206993203",
            "name": "Unofficial: Vin Diesel"
          }
        ]
      }
    },
    {
      "network": "linkedin",
      "is_connected": false
    },
    {
      "network": "twitter",
      "is_connected": false
    }
  ],
  "status": 200
}
```

##### Social Media Get User Pages List
##### Access
Admin Only
##### Endpoint
Get- /social_media/get_page_list
##### Response Parama
```javascript
{
  "data": [
    {
      "id": "792685144177180",
      "name": "Test Page",
      "category": "Entertainer"
    },
    {
      "id": "1632601206993203",
      "name": "Unofficial: Vin Diesel",
      "category": "Album"
    }
  ],
  "status": 200
}
```

#### Social Media Connect pages
##### Access
Admin Only
##### Endpoint
Get- /social_media/save_page
##### Request Params
| Name | Value
--- | --- |
| **page_ids[]** |(required)array of page ids
##### Response Parama
```javascript
{
  "message": "Page saved successfully.",
  "status": 200
}
```
### Account Managers
#### Add Account Manager
##### Endpoint
Post- /account_managers
##### Request Params
| Name | Value
--- | --- |

| **address_line_1** | (optional)
| **managing_state_id** |(required)
| **group_id** |(required) refer group list for account-managers
##### Response Params
```javascript
{
    “message”: “Account Manager saved successfully”,
    “status”: 200
}
```

#### Update Account Manager
##### Endpoint
PUT- /account_managers/{id}
##### Request Params
| Name | Value
--- | --- |
| **first_name** | First name 
| **last_name** | Last name
| **state_id** | Id associate to state
| **managing_state_id** |(required)
##### Response Params

#### Account Managers List
##### Endpoint
Get- /account_managers/list
##### Response Params
```javascript
{
    “data”: [
        {
            “id”: 1,
            “first_name”: “Jacinto”,
            “last_name”: “Schneider”
        },
        {
            “id”: 2,
            “first_name”: “Damien”,
            “last_name”: “Braun”
        }
}
    ],
    “status”: 200
}
```
#### Account Managers List With Full Detail
##### Endpoint
Get- /account_managers
##### Request Params (for sorting)
| Name | Value
--- | --- |
| **id** | By id
| **first_name** | By name
| **state_id** | By region
| **contact** | By contact number
| **email** | By email address
##### Response Params
```javascript
{
    “data”: [
        {
            “id”: 1,
            “first_name”: “Jacinto”,
            “last_name”: “Schneider”,
            “state”: “Washington”,
            “trades”: [],
            “contact”: “(087)723-2114x204”,
            “email”: “grant.chandler@rosenbaummann.com”,
            “notes”: “Earum et ea voluptatem tempore. Ratione quia officiis voluptatem accusamus. Aut perferendis nemo molestias. Aut sed ipsam molestiae nobis.”
        },
        {
            “id”: 2,
            “first_name”: “Damien”,
            “last_name”: “Braun”,
            “state”: “Delaware”,
            “trades”: [],
            “contact”: “730-254-1731x0998”,
            “email”: “tracey42@gmail.com”,
            “notes”: “In totam qui voluptas repellat. Voluptatem laudantium recusandae dolor suscipit inventore rerum sit et. Quod sint nam aspernatur nobis  eferred beatae. Qui illo cumque in. Labore nihil excepturi quia et aut sapiente.”
        }
    ],
    “paginator”: {
        “total_count”: 6,
        “total_page”: 2,
        “current_page”: 1,
        “limit”: 3
    },
    “status”: 200
}
```
#### View Account Manager
##### Endpoint
Get- /account_managers/{id}

#### Account Manager Delete
##### Endpoint
DELETE- /account_managers/{id}

#### Account Manager Verify
##### Endpoint
GET- /account_managers/verify/{uuid}

#### Account Manager Upload Profile Picture
##### Endpoint
Post- /account_managers/profile_pic
##### Request Params
| Name | Value
--- | --- |
| **account_manager_id** | required
| **image** | required
##### Response Params
```javascript
{
  "message": " Profile picture updated successfully.",
  "data": {
  },
  "status": 200
}
```

#### Account Manager Delete Profile Picture
#### Endpoint
Delete- /account_managers/profile_pic
##### Request Params
| Name | Value
--- | --- |
| **account_manager_id** | required
##### Response Params
```javascript
{
  "message": "Profile pic removed.",
  "status": 200
}
```
#### Account Manager Workcenter
#### Endpoint
Get- /account_managers/workcenter/{id}

#### Account Manager Activate Or Deactivate
#### Endpoint
Post- /account_managers/activation/{id}
##### Request Params
| Name | Value
--- | --- |
| **active** | bool(0(deactivate),1(active) )

### Countries list
#### Endpoint
Get- /countries

##### Request Params 
| Name | Value
--- | --- |
| **company_id** | send company id to get company's countries

#### Response Params
```javascript
{
    “data”: [
        
    ],
    “status”: 200
}
```
