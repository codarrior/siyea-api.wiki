## Overview

This document gives general explanation of the Siyea API.

The basepath of the APIs is 
```endpoint
https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/
```

All apis should include Api Key in the header

```endpoint
x-api-key: {api_key}
```

All apis have content type of application/json

```endpoint
Content-Type: application/json
```

All api parameters are included in json format in the request body 

## Customer

### Create Customer

Creates a new customer

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-customer
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-customer
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "first_name": "Jerry",
  "last_name": "Conard",
  "customer_no": "4214",
  "address": "2935 Southwood Drive - Alameda - SF - CA",
  "mobile": "3425212",
  "other_phone": "3421252",
  "email": "test@gmail.com",
  "work_contact_number": "12345678",
  "job_title": "Project Manager",
  "company_id": "324",
  "marital_status": "Married"
}
```

Property | Description
---|---
`first_name` | the first name of the customer
`last_name` | the last name of the customer
`customer_no` | the identifier for the customer
`address` | (optional) the address
`mobile` | (optional) the mobile number of the customer
`other_phone` | (optional) the other phone number of the customer
`email` | (optional) unique email address of the customer
`job_title` | (optional) the job title
`company_id` | the unique identifier of the company
`marital_status` | (optional) "Married" or not

#### Example response

```json
{
  "success": true,
  "data": {
    "id": {new customer id}
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "First name is required"
}
```



### Update Customer

Update existing customer data

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-customer
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-customer
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "id": "101",
  "first_name": "Jerry",
  "last_name": "Conard",
  "address": "2935 Southwood Drive - Alameda - SF - CA",
  "mobile": "3425212",
  "other_phone": "3421252",
  "work_contact_number": "12345678",
  "job_title": "Project Manager",
  "company_id": "324",
  "marital_status": "Married"
}
```

Property | Description
---|---
`id` | the customer id
`first_name` | (optional) the first name of the customer
`last_name` | (optional) the last name of the customer
`address` | (optional) the address
`mobile` | (optional) the mobile number of the customer
`other_phone` | (optional) the other phone number of the customer
`job_title` | (optional) the job title
`company_id` | (optional) the unique identifier of the company
`marital_status` | (optional) "Married" or not

#### Example response

```json
{
  "success": true,
  "data": {
    "id": {updated customer id}
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Something went wrong"
}
```



## Invoice

### Create Invoice

Creates a new invoice

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-invoice
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-invoice
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "invoice_no": "1009",
  "invoice_date": "2017-03-01",
  "customer_no": "4214",
  "invoice_note": "Invoice for the delivery",
  "prior_balance": "10",
  "updated_prior_balance": "10",
  "payment_received": "100",
  "current_fees": "0",
  "advanced_costs": "0",
  "total_amount_due": "900",
  "company": "20"
}
```

Property | Description
---|---
`invoice_no` | the invoice number
`invoice_date` | the invoice date
`customer_no` | the customer number
`invoice_note` | (optional) the invoice note
`prior_balance` | (optional) the prior balance
`updated_prior_balance` | (optional) the updated prior balance
`payment_received` | (optional) the received payment
`current_fees` | (optional) the current fee
`advanced_costs` | (optional) the advanced costs
`total_amount_due` | (optional) the total amount due
`company` | the company id

#### Example response

```json
{
  "success": true,
  "data": {
    "id": {new invoice id}
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Invoice number is required"
}
```



### Update Invoice

Updates existing invoice

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-invoice
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-invoice
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "id" : "35",
  "invoice_no": "1009",
  "invoice_date": "2017-03-01",
  "customer_no": "4214",
  "invoice_note": "Invoice for the delivery",
  "prior_balance": "10",
  "updated_prior_balance": "10",
  "payment_received": "100",
  "current_fees": "0",
  "advanced_costs": "0",
  "total_amount_due": "900",
  "company": "20"
}
```

Property | Description
---|---
`id` | the invoice id
`invoice_no` | (optional) the invoice number
`invoice_date` | (optional) the invoice date
`customer_no` | (optional) the customer number
`invoice_note` | (optional) the invoice note
`prior_balance` | (optional) the prior balance
`updated_prior_balance` | (optional) the updated prior balance
`payment_received` | (optional) the received payment
`current_fees` | (optional) the current fee
`advanced_costs` | (optional) the advanced costs
`total_amount_due` | (optional) the total amount due
`company` | (optional) the company id

#### Example response

```json
{
  "success": true,
  "data": {
    "id": {updated invoice id}
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Something went wrong"
}
```


