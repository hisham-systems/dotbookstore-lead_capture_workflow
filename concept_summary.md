---
project: "Dot Bookstore - Book Club Waitlist"
team: "Discoverability Team, LitSphere"
prepared_for: "Priya (Product Manager), Marketing Director"
prepared_by: "Hisham A., Business Analyst"
email_address: contact@hisham.systems
date: 2026-12-08
---

# Concept Summary & Workflow Plan: Dot Dookstor Lead Capture

## 1. Limitations of Current Static Site
### The Opportunity Cost
The opportunity to capture leads data through website visits is lost due to
functional gap in the website build, thus incurring an opportunity cost that can
be reflected in lost customer acquisitions and sales down the sales funnel.

### Static Site Limitations
The current live website of Dot Bookstores is limited in capability to static
presentation of information as it is built as a static website rather than a
dynamic one. Static websites provide light-weight, fast-to-load, static HTML
pages that cannot dynamically change based on events or inputs, nor can it be
generated dynamically from the web server. This limitation comes down to the
very technologies they are built on: HTML, CSS, and browsers' web engines.

## 2. GET vs POST Requests

In order for the website to collect user data and send it through the network
back to the serve, it has to respond to user actions and make an HTTP (Hypertext
Transfer Protocol) requests to instruct the web server to handle the data
payload properly.

While the GET HTTP command is used to fetch data from the server for
presentation to the user on the browser, or other use cases, as it is the
current case with the website, the POST command is rather used to instruct the
web server that the data sent shall be created as a resource, or used to modify
a resource already existing, possibly via a simple script, a more complex
service, or even a database.

The interested reader should read :https://blog.postman.com/get-vs-post/ or any
similar reading for further technical explanations.

## 3. Google Forms vs. Custom Backend
Web servers can take actions based on POST commands received from a client, but
they themselves are not data handlers in the sense of a database or any data
storate system. Accordingly, a data management solution must be proposed that
aligns with the current sate of the business, and hence its current
needs, but also accounts for current objectives for the near-term future.

We propose here two alternative solutions, each with its advantages
and disadvantages.

**Option A: Embedded Google Form**
* **Pros:** light-weight, highly-available, cost-effective.
* **Cons:** difficult to style to match the site look-and-feel, requires
  futher scripting to capture the data into a data store (e.g., Google
  Sheets spreadsheet).

**Option B: Custom Backend Script**
* **Pros:** full control on performance and data storage.
* **Cons:** requires maintenance, data backups costs.

**Evaluation & Recommendation:** 
To ensure the business builds its own soverignty over its resources,
which is a major concern nowadays, and to keep the website properly
representing the business to the customers with full branding, we recommend
that you build a backend service that will capture form repsonses from the
site, records leads to a PostgreSQL database, and exposes that data to the
marketing team via any BI tool for analysis and marketing targeting.

## 4. Proposed Lead Capture Workflow
In order to enable the business to take advantage of this opportunity, we
propose implementing the process demonstrated by the below BPMN diagram:

![Lead Capture Process Diagram](models/output/lead_capture_process.png)

## 5. Data Validation Plan
The data validation rules are fully specified by the DMN (decision model &
notation) models found attached under `models/src/`.
Please use a tool like Camunda Modeller to view them.
