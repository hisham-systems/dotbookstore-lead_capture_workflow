---
project: "Dot Bookstore - Book Club Waitlist"
team: "Discoverability Team, LitSphere"
prepared_for: "Priya (Product Manager), Marketing Director"
prepared_by: "Hisham A., Business Analyst"
email_address: contact@hisham.systems
date: 2026-12-08
---

# Concept Summary & Workflow Plan: Dot Bookstore Lead Capture

## 1. Limitations of Current Static Site
### 1.1 The Opportunity Cost
The opportunity to capture leads data through website visits is lost due to
functional gap in the website build, thus incurring an opportunity cost that can
be reflected in lost customer acquisitions and sales down the sales funnel.

### 1.2 Static Site Limitations
The current live website of Dot Bookstores is limited in capability to static
presentation of information as it is built as a static website rather than a
dynamic one. Static websites provide light-weight, fast-to-load, static HTML
pages that cannot dynamically change based on events or inputs, nor can it be
generated dynamically from the web server. Therefore, static sites only serve
fixed files, has no program to receive a submission, and nowhere to save it.
This limitation comes down to the very technologies they are built on: HTML,
CSS, and browsers' web engines.

## 2. GET vs POST Requests

In order for the website to collect user data and send it through the network
back to the server, it has to respond to user actions and make an HTTP (Hypertext
Transfer Protocol) requests to instruct the web server to handle the data
payload properly. A client is any software that initiates a request to a server,
and the server is whatever service asked by the client for data or to take
action, or both.

To understand clients and servers, imagine a mail delivery system. A mail client
sends the email subject, body and other information (such as To, Cc, and Bcc) to
a mail server and asks it to deliver it to another mail server. The mail server
reads the email information, and follows specific protocols to send the email to
the intended servers and returns a confirmation to the client that it was sent,
or an error if sending fails.

While the GET HTTP command is used to fetch data from the server for
presentation to the user on the browser, or other use cases, as it is the
current case with the website, the POST command is rather used to instruct the
web server that the data sent shall be created as a resource, or used to modify
a resource already existing, possibly via a simple script, a more complex
service, or even a database.

Another distinction between GET and POST, is that GET commands require setting
the query components in the URL instead of the request body, and is exposed to
the browser. For example, https://www.crm.com/lead?id=666, would request the
lead record with id = 666. On the other hand, data sent with a POST command are
set as part of the request body and encrypted by the HTTPS (S stands for
**Secure**) protocol.

For this use case, the POST command shall be used to instruct the server to
submit the form response as a dataset in the data storage solution. While the
web server is responsible for receiving and interpreting the request and the
command it delivers, the backend logic is responsible for handing the data
payload: validating it, structuring it if needed, and saving it in the data
storage.

The interested reader should read :https://blog.postman.com/get-vs-post/ or any
similar reading for further technical explanations.

## 3. Google Forms vs. Custom Backend
Web servers can take actions based on POST commands received from a client, but
they themselves are not data handlers in the sense of a database or any data
storage system. Accordingly, a data management solution must be proposed that
aligns with the current state of the business, and hence its current
needs, but also accounts for current objectives for the near-term future.

We propose here two alternative solutions, each with its advantages
and disadvantages.

**Option A: Embedded Google Form**
- **Pros:**
  - **Highly-available**: using a Google form means the form data capture
    service will be highly available as it inherits the same service-level
    provision of Google Workspace for Business. Also, the form can be used as a
    standalone web form should the website itself go down for any reason.
  - **Cost-effective**: Google Forms can be used as free option as part of a
    Google account, or used with any Google Workspace for Businesses account,
    which costs as little as USD 6 per user per month.
- **Cons:**
  - **Branding**: difficult to style to match the site look-and-feel, requires
  further scripting to capture the data into a data store (e.g., Google
  Sheets spreadsheet).
  - **Performance**: Google Forms embedding in a site can be less performant
    that using a native site form, this is because Google Forms embedding
    requires using a `<ifram>` construct in HTML, which invokes extra network
    requests, demands heavy third-party JavaScript code, and imposes potential
    layout shifts.

**Option B: Custom Backend Script**
- **Pros:**
  - **Performance**: full control on performance and data storage, as a native
    form is faster to load, uses the website resources, and will be fully in
    alignment with the data storage and schema of choice.
  - **Data Sovereignty**: A custom backend script with a data storage of choice
    will allow the business to keep full control of the data collected, but also
    responsible for the safety of that data.
  - **Branding**: styling a native website form is easier to control via CSS
    than a `<iframe>` embedded inside the website, which inherits the styling
    of its original website.
- **Cons:**
  - **Operational Overhead**: a self-deployed backend script and a custom form
  require continuous maintenance, which introduces an overhead cost and time
  use, which can yield more valuable outcomes/outputs if invested in higher ROI
  activities.
  - **Data Backups**: continuous data backups costs more storage hardware, either
    on-premises or via a VPS or a cloud provider.

**Evaluation & Recommendation:** 
To ensure the business builds its own sovereignty over its resources,
which is a major concern nowadays, and to keep the website properly
representing the business to the customers with full branding, we recommend
that you build a backend service that will capture form responses from the
site, records leads to a PostgreSQL database, and exposes that data to the
marketing team via any BI tool for analysis and marketing targeting.

### 3.1 Data Storage Consideration
PostgreSQL database engines are highly versatile for many business needs, and
easily scale as the business grows. As our recommendation is to store the data
in an PostgreSQL database, we shall implement a simple schema to hold three
entities: form submissions and contacts. Leads shall be captured in the CRM
system database and cross-referenced to the contacts and form submissions they
were created from for referential integrity.

The two tables that shall be created in the database, will have _at minimum_ the
following fields:
------------------------------
|Field Name|Field Type|Tables|
|----------|----------|------|
|ID|Integer|Form Submissions, Contacts|
|Source ID|Integer|Contacts|
|Created On|Datetime|Form Submissions, Contacts|
|First Name|Text|Form Submissions, Contacts|
|Second Name|Text|Form Submissions, Contacts|
|Mobile Number|Text|Form Submissions, Contacts|
|Email Address|Text|Form Submissions, Contacts|
|Message|Text|Form Submissions|

Note: the server shall return a 200 OK status message back to the client upon
success, or an error code if the submission failed for any reason.

## 4. Proposed Lead Capture Workflow
In order to enable the business to take advantage of this opportunity, we
propose implementing the process demonstrated by the below BPMN diagram:

![Lead Capture Process Diagram](models/output/lead_capture_process.png)

### What are BPMN and DMN

BPMN stands for Business Process Model and Notation, and it is a visual notation
used to model, demonstrate, analyse, and improve business processes using a
syntax that is easily understood by humans, both technicals and non-technical
users, while also being fully specified as a computational model that some
workflow engines can run. Examples of such engines are Camunda, Flowable, and
Operation.

DMN on the other hand stands for Decision Model and Notation, and it is a visual
representation of decision rules that maps inputs to specific outputs, helping
in specifying business rules, analysing them, and using them as decision
components in BPMN diagrams. DMN are basically formed as tables that have inputs
as a group of columns, and outputs as a facing group of other columns. And for
many purposes, DMN tables leverage FEEL(Fairly Easy Express Language) to model
mathematical or relational formulae. FEEL is simply an abstract language that
can model computations without being relatable to a specific programming
language.

To read the BPMN model, look at the lanes. Each late represents an entity (like
a company or an employee) or a system. Lines with arrows inside lanes model
sequence of tasks or events. Lines that cross the lane's boundary (the dotted
arrows) represent communication between the entities or systems the lanes
represents. Each flow starts and ends with events. The start event is usually
something that happens outside the process, while the end event is the last
change the system reaches at the end of the process execution.

The squares with icons at their right-left corners, usually represent tasks.
Some are tasks executed by humans (see the person icon) and others represents
scripts or system services.

## 5. Data Validation Plan
The data validation rules are fully specified by the DMN (decision model &
notation) models found attached under `models/src/`.
Please use a tool like Camunda Modeller to view them.
