### Job Progress Web API Specifications.
This document is to keep specifications of the Job Progress Web API

**Endpoint:** www.jobprogress.com/api/v1

1. **[Subscriber](#user-content-subscriber)**
    1. **[Add Subscriber](#user-content-add-subscriber)**
    2. **[List Subscribers](#user-content-list-subscribers)**
    3. **[View Subscriber](#user-content-view-subscriber)**
    4. **[Subscriber Signup](#user-content-subscriber-signup)**
    5. **[Edit Subscriber](#user-content-edit-subscriber)**
    6. **[Workcenter](#user-content-workcenter)**
    7. **[Add Subscriber billing details](#user-content-add-subscriber-billing-details)**
    8. **[Update Billing (Card details)](#user-content-update-billing-card-details)**
    9. **[Update Billing (Address details)](#user-content-update-billing-address-details)**
    10. **[View Billing details](#user-content-view-billing-details)**
    11. **[Subscriber Activation](#user-content-subscriber-activation)**
    12. **[Subscriber Suspend](#user-content-subscriber-suspend)**
    13. **[Subscriber Reactivate](#user-content-subscriber-reactivate)**
    14. **[Subscriber Unsubscribe](#user-content-subscriber-unsubscribe)**
    15. **[Subscriber Terminate](#user-content-subscriber-terminate)**
2. **[Company](#user-content-company)**
    1. **[Company User](#user-content-company-user)**
        1. **[Add User](#user-content-add-user)**
        2. **[Add Standard User](#user-content-add-standard-user)**
        3. **[Edit User](#user-content-edit-user)**
        4. **[List Users](#user-content-list-users)**
        5. **[View User](#user-content-view-user)**
        6. **[Upload Profile Pic](#user-content-upload-profile-pic)**
        7. **[Delete LabourProfile Pic](#user-content-delete-profile-pic)**
        8. **[User Activate Or Deactivate](#user-content-user-activate-or-deactivate)**       
        9. **[User Daily Plans Count](#user-content-user-daily-plans-count)**
        10. **[Change Role](#user-content-change-role)**
        11. **[Forgot password](#user-content-forgot-password)** 
        12. **[Reset Password](#user-content-reset-password)**
        13. **[Add Or Update Signature](#user-content-add-or-update-signature)**
        14. **[Get Signatures](#user-content-get-signature)**
        15. **[Get Users Listing](#user-content-get-users-listing)**  
    2. **[Add company note](#user-content-add-company-note)**
    3. **[List company notes](#user-content-list-company-notes)**
    4. **[Upload Company logo](#user-content-upload-company-logo)**
    5. **[Companies Trades list](#user-content-companies-trades-list)**
    6. **[Company Setup Actions List](#user-content-company-setup-actions-list)**
    7. **[Company states save](#user-content-company-states-save)**
    8. **[Get Company States](#user-content-get-company-states)**
    9. **[Social Media](#user-content-social-media)**
        1. **[Social Media Connect](#user-content-social-media-connect)**
        2. **[Social Media Linkedin Connect](#user-content-social-media-linkedin-connect)**
        3. **[Social Media Share](#user-content-social-media-share)**
        4. **[Social Media Disconnect](#user-content-social-media-disconnect)**
        5. **[Social Media Connects List](#user-content-social-media-connects-list)**
        6. **[Social Media Get User Pages List](#user-content-social-media-get-pages-list)**
        7. **[Social Media Connect pages](#user-content-social-media-connect-pages)**
        
3. **[Account Managers](#user-content-account-managers)**
    1. **[Add Account Manager](#user-content-add-account-manager)**
    2. **[Update Account Manager](#user-content-update-account-manager)**
    3. **[Account Managers List](#user-content-account-managers-list)**
    4. **[Account Managers List With Full Detail](#user-content-account-managers-list-with-full-detail)**
    5. **[View Account Manager](#user-content-view-account-manager)**
    6. **[Account Manager Delete](#user-content-account-manager-delete)**
    7. **[Account Manager Verify](#user-content-account-manager-verify)**
    8. **[Account Manager Upload Profile Picture](#user-content-account-manager-upload-profile-picture)**
    9. **[Account Manager Delete Profile Picture](#user-content-account-manager-delete-profile-picture)**
    10. **[Account Manager Workcenter](#user-content-account-manager-workcenter)**
    11. **[Account Manager Activate Or Deactivate](#user-content-account-manager-activate-or-deactivate)** 
4. **[Countries list](#user-content-countries-list)**

### Subscriber
#### Add Subscriber
Create new subscriber in the system. Expects company information and admin user (subscriber information) to be passed in and an array of trades which subscriber deals in.

##### Access
Super Admin
##### Endpoint
POST - /subscribe
##### Request Params
| Name| Value 
--- | --- |
| **company_name** | Company name 
| **office_email** | Primary email id of the company
| **office_phone** | Primary Contact no of the company
| **office_fax** | Fax number of company
| **office_additional_phone** | Array of additional phone numbers
| **office_additional_email** | Array of additional email addresses
| **office_address** | Office address of company
| **office_address_line_1** | Office address line 1 
| **office_city** | City name of company
| **office_state_id** | Id associate to states table
| **office_zip** | Office zip code
| **office_country_id** | Id associate to countries table 
| **account_manager_id** | Id associate to account manager
| **logo** | Company logo image name
| **timezone** | Company timezone
| **first_name** | Subscriber’s first name
| **last_name** | Subscriber’s last name
| **password** | Subscriber password
| **password_confirmation** | Confirmation password
| **notes** | Text
| **product_id** | Id Associate to a product
##### Response
Body:
```javascript
{
    "message": "Subscriber save successfully.",
    "subscriber": {
        "id": 1,
   "company_name": "Murazik and Sons",
    "office_email": "modesto95@block.com",
    "office_phone": "98745631200",
    "office_address": "21646",
    "office_address_line_1": "",
    "office_fax": "98745631200",
    "office_street": null,
    "office_city": "ldh",
    "office_zip": "10011",
    "office_state_id": 1,
    "office_state": {
        "id": 1,
        "name": "Alabama",
        "code": "AL",
        "country_id": 1
    },
    "office_country_id": 1,
    "office_country": {
        "id": 1,
        "name": "United States",
        "code": "us"
    },
    "logo": null,
    "subscription_date": "2014-11-27 10:00:58",
    "account_manager_id": 1,
    "status": 200        
     ]
   }
}
```
#### List Subscribers
Return list of all subscribers
##### Access
Super Admin
##### Endpoint
Get - /subscribers
##### Request Params
| Name | Value 
--- | --- | 
| **Includes** | Array of keys :-  **subs** -- To  get company’s subscriber user (Admin) **account_manager** -- To get company’s account manager **notes** -- To get company’s notes array **meta** -- To get meta data like users and contratores counts **subscription** -- To get company's subscription details
##### sorting:-
| Name | Value 
--- | --- |
| **id** | By id
| **Name** | By Company Name
| **created_at** | By Subscription date
| **users.first_name** | By admin
| **users.email** | By email
| **keyword** | Combine searchby user full name or company name

##### searching:-
| Name | Value 
--- | --- |
| **account_manager_id**  | Id associate to account manager
| **company_name** | Company name
| **company_id** | Id of company
| **Admin** | Name of company admin 
| **Email** | Email address of admin
| **activation_date** | date fromate **Y-m-d**
| **activation_date_end** | date format **Y-m-d**
| **activated** | status: true**(1)** or false**(0)**

##### Response Params
Body:
```javascript
 {
    "id": 1,
    "company_name": "Murazik and Sons",
    "office_email": "modesto95@block.com",
    "office_phone": "98745631200",
    "office_address": "21646",
    "office_address_line_1": "",
    "office_fax": "98745631200",
    "office_street": null,
    "office_city": "ldh",
    "office_zip": "10011",
    "office_state_id": 1,
    "office_state": {
        "id": 1,
        "name": "Alabama",
        "code": "AL",
        "country_id": 1
    },
    "office_country_id": 1,
    "office_country": {
        "id": 1,
        "name": "United States",
        "code": "us"
    },
    "logo": null,
    "subscription_date": "2014-11-27 10:00:58",
    "account_manager_id": 1,
    "status": 200
}
```  
#### View Subscriber
##### Endpoint
Get - /subscriber/show
##### Headers
| Name | Value
--- | --- |
| **company-scope** | Company id (required)
##### Request Params
| Name | Value
--- | --- |
| **Includes** | Array of keys :- **subs**    – To  get company’s subscriber user (Admin) **account_manager**  – To get company’s account manager **notes**   – To get company’s notes array **meta**  – To get meta data like users and contratores counts **subscription** -- To get company's subscription details **coupons_redeemed** -- To get applied coupons **ev_client** -- To get Eagle view client *quickbook* -- to get quickbook company id
##### Response Params
```javascript
Body:
 {
    "id": 1,
    "company_name": "Murazik and Sons",
    "office_email": "modesto95@block.com",
    "office_phone": "98745631200",
    "office_address": "21646",
    "office_address_line_1": "",
    "office_fax": "98745631200",
    "office_street": null,
    "office_city": "ldh",
    "office_zip": "10011",
    "office_state_id": 1,
    "office_state": {
        "id": 1,
        "name": "Alabama",
        "code": "AL",
        "country_id": 1
    },
    "office_country_id": 1,
    "office_country": {
        "id": 1,
        "name": "United States",
        "code": "us"
    },
    "logo": null,
    "subscription_date": "2014-11-27 10:00:58",
    "account_manager_id": 1,
    "status": 200
}
```
#### Subscriber Signup
##### Endpoint
POST - /subscriber/signup
##### Request Params
| Name | Value
--- | --- |
| **company_details[]** | Array of company details with following fields
| **company_details[company_name]** | Company name
| **company_details[phone]** | Primary Contact no of the company
| **company_details[email]** | Primary email id of the company
| **company_details[address]** | Office address of company
| **company_details[address_line_1]** | Office address line 1 
| **company_details[city]** | City name of company
| **company_details[state_id]** | Id associate to states table
| **company_details[country_id]** | Id associate to countries table
| **company_details[zip]** | Office zip code
| **company_details[fax]** | Fax number of company
| **company_details[additional_phone]** | Array of additional phone numbers
| **company_details[additional_email]** | Array of additional email addresses
| **company_details[trades]** | Array of trades ids
| **company_details[timezone]** | Timezone string
| **company_details[company_country]** | Country id
| **company_details[states]** | Array of states ids
| **company_details[account_manager_id]** | (optional) Id Associate to Account Manager
|  | 
| **admin_details[]** | Array of company's admin details with following fields
| **admin_details[first_name]** | First name of admin user
| **admin_details[last_name]** | Last name of admin user
| **admin_details[email]** | email address of admin user (it will used as username)
| **admin_details[password]** | Password of min length 6
| **admin_details[password_confirmation]** | Confirm password
| **admin_details[same_as_company_address]** | Address same as company address - Bool value ( If it is true next address fields not required )
| **admin_details[address]** | Address
| **admin_details[address_line_1]** | Address line one
| **admin_details[city]** | City
| **admin_details[state_id]** | State id
| **admin_details[country_id]** | Country id
| **admin_details[zip]** | Zip or postal code
| |
| **billing_details[]** | Array of billing details with following fields
| **billing_details[cards_details]** | Array of card details
| **billing_details[token]** | Billing Recurly token
| **billing_details[product_id]** | Product id associate to products table
| **billing_details[setup_fee_coupon]** | Setup fee coupon code
| **billing_details[monthly_fee_coupon]** | Monthly fee coupon code
| **billing_details[email]** | Billing Email address
| **billing_details[same_as_company_address]** | (bool value) Whether billing address is same as company address
| |
| **billing_address[]** | Array of billing address fields
| **billing_address[address]** | Billing address
| **billing_address[address_line_1]** | Address line one
| **billing_address[city]** | City name
| **billing_address[state_id]** | State id associate to state table
| **billing_address[country_id]** | Country id associate to country table
| **billing_address[zip]** | zip or postal code

#### Edit Subscriber
##### Headers
| Name | Value
--- | --- |
| **company-scope** | Company id (required)
##### Endpoint
Put - / subscriber/update
##### Request Params
| Name | Value
--- | --- |
| **company_name** | Company name
| **office_email** | Primary email id of the company
| **office_phone** | Primary Contact no of the company
| **office_fax** | Fax number of company
| **office_additional_phone** | Array of additional phone numbers
| **office_additional_email** | Array of additional email addresses
| **office_address** | Office address of company
| **office_address_line_1** | Office address line 1 
| **office_city** | City name of company
| **office_state_id** | Id associate to states table
| **office_zip** | Office zip code
| **office_country_id** | Id associate to countries table 
| **account_manager_id** | Id associate to account manager
| **logo**| Company logo image name
##### Response Params
```javascript
{
    "message": "Company updated successfully.",
    "status": 200
}
```
---

#### Workcenter
##### Endpoint
Get - /workcenter

##### Add Subscriber billing details
Add customers billing details after creating a subscriber
##### Endpoint
POST - /subscriber/billing
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Id associate to a Company
| **token** | Recurly billing token
| **card_details** | Card details array
| **address** | Billing address
| **address_line_1** | Billing address line 1
| **city** | City name
| **state_id** | State Id
| **country_id** | Country Id
| **zip** | Zip or Postal code
| **email** | Billing email address

##### Update Billing (Card details)
##### Endpoint
POST - /subscriber/billing
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Id associate to a Company
| **token** | Recurly billing token
| **card_details** | Card details array
| **address** | Billing address
| **address_line_1** | Billing address line 1
| **city** | City name
| **state_id** | State Id
| **country_id** | Country Id
| **zip** | Zip or Postal code
| **email** | Billing email address

##### Update Billing (Address details)
##### Endpoint
PUT - /subscriber/billing
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Id associate to a Company
| **address** | Billing address
| **address_line_1** | Billing address line 1
| **city** | City name
| **state_id** | State Id
| **country_id** | Country Id
| **zip** | Zip or Postal code
| **email** | Billing email address

##### View Billing details
##### Endpoint
GET - /subscriber/billing
##### Request Params
| Name | Value
--- | --- |
| **company_id** | Id associate to a Company

###Subscriber Activation
Activate the subscriber after billing
##### Endpoint
POST - /subscriber/activation
##### Request Params
| Name | Value
--- | --- |
| **company_id** | (Required) Id associate to a Company

###Subscriber Suspend
##### Access
Super Admin
##### Endpoint
POST - /subscriber/suspend
##### Request Params
| Name | Value
--- | --- |
| **company_id** | (Required) Id associate to a Company
| **password**   | (Required)

###Subscriber Reactivate
##### Access
Super Admin
##### Endpoint
POST - /subscriber/reactivate
##### Request Params
| Name | Value
--- | --- |
| **company_id** | (Required) Id associate to a Company
| **password**   | (Required)

###Subscriber Unsubscribe
##### Access
Admin
##### Endpoint
POST - /subscriber/unsubscribe
##### Request Params
| Name | Value
--- | --- |
| **company_id** | (Required) Id associate to a Company
| **password**   | (Required)

###Subscriber Terminate
##### Access
Super Admin
##### Endpoint
POST - /subscriber/terminate
##### Request Params
| Name | Value
--- | --- |
| **company_id** | (Required) Id associate to a Company
| **password**   | (Required)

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
| **last_name** | Last name of user
| **position** | Position of user (string)
| **group_id** |Id associate to g
| **Departments** | Array of departments ids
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
| **admin_privilege** | User will have admin privilege (bool)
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
| **last_name** | Last name of user
| **position** | Position of user (string)
| **Departments** | Array of departments ids
| **address** | Address of user
| **address_line_1** | Second address of user
| **City** | City name 
| **state_id** | Id associate to state
| **Zip** | Zip code
| **country_id** | Id associate to country
| **Phone** | Phome number
| **Email** | Email address
| **password** | Password for login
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
        }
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
| **first_name** | First name 
| **last_name** | Last name
| **state_id** | Id associate to state
| **Trades** | Array of trades id
| **email** | Email Address
| **contact** | Contact number
| **notes** | Text
| **for_all_trades** | (bool) send 1 for true , 0  for false 
| **social_security_number** | Social Security Number
| **additional_emails** | Additional emails number array
| **additional_phones** | Additional Phone number array
| **address** | (required) Address
| **city** | (required) City
| **country_id** | (required) Country Id
| **zip** | (required) Zip Code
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
| **Trades** | Array of trades id
| **contact** | Contact number
| **email** | Email Address
| **notes** | Text
| **for_all_trades** | (bool) send 1 for true , 0  for false 
| **social_security_number** | Social Security Number
| **additional_emails** | Additional emails number array
| **additional_phones** | Additional Phone number array
| **address** | (required) Address
| **city** | (required) City
| **country_id** | (required) Country Id
| **zip** | (required) Zip Code
| **address_line_1** | (optional)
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
    "profile_pic": "http://127.0.0.101/uploads/account_mangers/1_1444047366.jpg"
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
        {
            “id”: 1,
            “name”: “United States”,
            “code”: “us”
        }
    ],
    “status”: 200
}
```