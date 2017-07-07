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
    "id": "{new customer id}"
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
    "id": "{updated customer id}"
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
    "id": "{new invoice id}"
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
    "id": "{updated invoice id}"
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


## Payment

### Create Payment

Creates a new payment

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-payment
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-payment
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "invoice_number": "149861119512532982",
  "reference_number": "149861119512532982",
  "unique_user_id": "4214",
  "deposit_amount": "935.32",
  "deposit_date": "2017-06-15 19:45:24",
  "payment_type": "1",
  "company": "35",
  "status": "1",
  "transaction_id": "txn_1AZzvGJSGCNNgLbPuFTUPOmJ",
  "fee": "8.00",
  "stripe_fee": "3.52",
  "stripe_charge_id": "ch_1AZzvGJSGCNNgLbP62Gw0jpe",
  "stripe_application_fee_id": "ch_1AZzvGDNSyioVWMIgLyqew0B",
  "reason_past_due": "11",
  "reason_past_due_desc": "It delayed"
}
```

Property | Description
---|---
`invoice_number` | the invoice number
`reference_number` | the reference number
`unique_user_id` | the unique user id of the customer
`deposit_amount` | the deposit amount
`deposit_date` | the deposit date
`payment_type` | (optional) the payment type
`company` | the company id
`status` | (optional) the status
`transaction_id` | (optional) the transaction id
`fee` | (optional) the fee
`stripe_fee` | (optional) the stripe fee
`stripe_charge_id` | (optional) the stripe charge id
`stripe_application_fee_id` | (optional) the stripe application fee id
`reason_past_due` | (optional) the reason number of the past due
`reason_past_due_desc` | (optional) the reason of the past due

#### Example response

```json
{
  "success": true,
  "data": {
    "deposit_id": "{new payment id}"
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



### Update Payment

Update existing payment

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-payment
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-payment
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "deposit_id": "21",
  "invoice_number": "149861119512532982",
  "reference_number": "149861119512532982",
  "unique_user_id": "4214",
  "deposit_amount": "935.32",
  "deposit_date": "2017-06-15 19:45:24",
  "payment_type": "1",
  "company": "35",
  "status": "1",
  "transaction_id": "txn_1AZzvGJSGCNNgLbPuFTUPOmJ",
  "fee": "8.00",
  "stripe_fee": "3.52",
  "stripe_charge_id": "ch_1AZzvGJSGCNNgLbP62Gw0jpe",
  "stripe_application_fee_id": "ch_1AZzvGDNSyioVWMIgLyqew0B",
  "reason_past_due": "11",
  "reason_past_due_desc": "It delayed"
}
```

Property | Description
---|---
`deposit_id` | deposit id
`invoice_number` | (optional) the invoice number
`reference_number` | (optional) the reference number
`unique_user_id` | (optional) the unique user id of the customer
`deposit_amount` | (optional) the deposit amount
`deposit_date` | (optional) the deposit date
`payment_type` | (optional) the payment type
`company` | the company id
`status` | (optional) the status
`transaction_id` | (optional) the transaction id
`fee` | (optional) the fee
`stripe_fee` | (optional) the stripe fee
`stripe_charge_id` | (optional) the stripe charge id
`stripe_application_fee_id` | (optional) the stripe application fee id
`reason_past_due` | (optional) the reason number of the past due
`reason_past_due_desc` | (optional) the reason of the past due

#### Example response

```json
{
  "success": true,
  "data": {
    "deposit_id": "{updated payment id}"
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


### Get Payments

Get Payments for the user

```endpoint
GET https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/get-payments
```

#### Example request

```curl
curl -X GET https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/get-payments
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request query

```endpoint
/get-payments?customer_no=121212&start_date=2017-09-01&end_date=2017-09-29
```

Property | Description
---|---
`customer` | field to identify the customers. Can be any of the following three: <br> {unique_user_id} : the unique user id <br> {customer_no} : the customer number <br> {customer} : the customer id
`start_date` | (optional) the start date
`end_date` | (optional) the end date


#### Example response

```json
{
  "success": true,
  "data": [
	  {
	    "customer_no": "{the customer number}",
		"amount": "{the payment amount}",
		"date": "{the payment date}",
		"company": "{the company id}",
		"fee": "{fee}",
		"stripe_fee": "stripe fee"
	  }
  ]
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Customer not exist"
}
```





## External Payment

### Create External Payment

Creates a new payment

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-external-payment
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/add-external-payment
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "customer_id": "1006",
  "payment_date": "2017-03-12",
  "amount": "950.00",
  "description": "partial payment",
  "source": "check",
  "unique_user_id": "4552",
  "company": "35",
}
```

Property | Description
---|---
`customer_id` | customer id
`payment_date` | the payment date
`amount` | the amount
`description` | (optional) the description
`source` | (optional) the source
`unique_user_id` | the unique user id
`company` | the company id


#### Example response

```json
{
  "success": true,
  "data": {
    "id": "{new external payment id}"
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Customer id is required"
}
```


### Update External Payment

Updates existing external payment

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-external-payment
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/update-external-payment
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "id": "20",
  "customer_id": "1006",
  "payment_date": "2017-03-12",
  "amount": "950.00",
  "description": "partial payment",
  "source": "check",
  "unique_user_id": "4552",
  "company": "35",
}
```

Property | Description
---|---
`id` | the id
`customer_id` | (optional) customer id
`payment_date` | (optional) the payment date
`amount` | (optional) the amount
`description` | (optional) the description
`source` | (optional) the source
`unique_user_id` | (optional) the unique user id
`company` | (optional) the company id


#### Example response

```json
{
  "success": true,
  "data": {
    "id": "{updated external payment id}"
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







## API Key

### Get API Key

Get API key for the company

```endpoint
POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/get-api-key
```

#### Example request

```curl
curl -X POST https://sf32e6t40f.execute-api.us-west-2.amazonaws.com/prod/get-api-key
```
#### Request Header

Key | Value
---|---
Content-Type | application/json
x-api-key | {api key}

#### Example request body

```json
{
  "id": "32",
  "email": "manager@abc.com",
}
```

Property | Description
---|---
`id` | the company id
`email` | the email of the company


#### Example response

```json
{
  "success": true,
  "data": {
    "api_key": "{the api key for the company}"
  }
}
```

#### Example error response

```json
{
  "success": false,
  "message": "Company not exist"
}
```