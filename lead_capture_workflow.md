# The Lead Capture Workflow

## Introduction
This document shows the proposed lead capture workflow (process) as a written
form rather than the more visual BPMN diagram supplied as an accompaniment to
the concept summary document. Albeit the fact that the diagram was required to
be in this .md file, I am not an ASCII artist, nor I am aspiring to be one!

## The Lead Capture Workflow
1. User navigates to the website
1. User fills in the Contact Us form
1. Website JavaScript script monitors the form fields for change:
  a. If a field changed: validate its value according to the following
  validation rules:

|Field Name|Field Value|Is Valid|
|---|---|---|
|Email|is null or is blank or is whitespace|false|
|Email|not matching the RegEx pattern "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"|false|
|Name|is null or less than 2 characters in length|false|
|Mobile Number|is null or not matching the RegEx pattern "^\\+[1-9]\\d{1,14}$"|false|
  b. If field values are still invalid: lock form and return error
  c. Keep iterating until user sets all fields to valid values
  d. If all values are valid: unlock the form (enable the submit button).
1. If the form is not-submitted for over 5 minutes, end the session and require
   a page reload.
1. The user submits the form.
1. The client (the web browser) sends the payload to the server as part of the
request data of a POST request of HTTPS.
1. The Server shall validate the data payload, according to the following rules:

|Session Valid| Email|Name|Mobile Number|Is Valid|Error Message|
|---|---|---|---|---|---|
|false|*|*|*|false|Invalid or expired session|
|true|null or blank or whitespaces|*|*|false|Email is required|
|true|not matching the RegEx pattern "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"|*|*|false|Invalid email format|
|true|*|null less than 2 characters in length|*|false|Name must be at least 2 characters|
|true|*|*|is null or not matching the RegEx pattern "^\\+[1-9]\\d{1,14}$"|false|Invalide mobile number|

1. If the data is invalid, the server shall return an error and stop.
1. If the data is valid, the server shall save the data in the data storage
specified.
1. The server creates a lead in the CRM system based on the contact data from
the submission.
