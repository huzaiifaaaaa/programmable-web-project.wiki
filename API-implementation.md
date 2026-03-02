# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*


|  Resource name       | Resource url                               | Resource description                         | Supported Methods | Implemented     |
|:-------------------:|:-------------------------------------------:|:--------------------------------------------:|:-----------------:|:---------------:|
| Signup  			  | /api/v1/signup/                             | Register a new user account                  | POST              | Yes |
| Login               | /api/v1/login/                             | Exchange credentials for JWT                 | POST              | Yes       |
| User Profile       | /api/v1/users/<uuid:user_key>/              | Retrieve user profile data                  | GET               | Yes        |
| Update User        | /api/v1/users/<uuid:user_key>/              | Update account details    | PUT               | Yes        |
| Delete User        | /api/v1/users/<uuid:user_key>/              | Permanently remove account                  | DELETE            | Yes        |
| Create Chat        | /api/v1/chats/                             | Create a new chat thread for a user          | POST              | Yes        |
| User Chat List     | /api/v1/users/<uuid:user_key>/chats/       | List all chat threads for a user            | GET               | Yes    |
| Continue Chat      | /api/v1/chats/<uuid:chat_key>/messages/    | Send a new message to an existing chat       | POST              | Yes     |
| Delete Chat        | /api/v1/chats/<uuid:chat_key>/             | Delete a specific chat               | DELETE            | Yes        |
| Message History    | /api/v1/chats/<uuid:chat_key>/messages/    | Get all messages in a thread                | GET               | Yes     |
| AI Models          | /api/v1/models/                            | List available AI engines (Cached)         | GET               | Yes       |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

The API implementation is verified through a functional testing suite using `pytest`.

#### Dependencies

* **pytest**: Framework for running functional tests.
* **coverage**: Tool for measuring statement coverage.
* **pytest-flask**: Utility for testing Flask applications.

#### How to Run Tests

1. **Initialize Environment**: Ensure the virtual environment is active and dependencies are installed.
2. **Execute Suite**:
```bash
pytest tests/test_api.py -v

```


3. **Generate Coverage Report**:
```bash
coverage run -m pytest tests/
coverage report -m

```

#### REST Client Input/Output Description

For manual testing (via Postman or Insomnia), ensure the following:

* **Headers**: `Content-Type: application/json` and `Authorization: Bearer <JWT_TOKEN>` for protected routes.
* **Body**: JSON objects for `POST` and `PUT` methods.
* **Response**: Every response includes a standard JSON body and an appropriate HTTP status code (e.g., `201` for creation, `401` for expired tokens).

---

## 3. Reflection: Errors Solved via Testing

> Through the implementation of our functional test suite, we identified and resolved three critical issues:
> 1. **Authorization Bypass**: Initial tests revealed that any valid JWT could access any user profile. We solved this by implementing a check in `get_user` to ensure the `user_key` in the URL matches the `user_key` in the token claims.
> 2. **Payload Over-Injection**: We discovered that a user could manually send a `user_role` in a `PUT` request to escalate their privileges. We added logic in `update_user` to explicitly forbid modifications to the role field.
> 3. **Database Integrity**: Testing for duplicate emails highlighted a missing `db.session.rollback()` in our exception handling, which was causing subsequent requests to fail. This was corrected to ensure the session remains clean after a `409 Conflict`.
> 
> 

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

Here are the core REST principles we follow, together with their concrete implementation in the current API:

## 1. Addressability

Addressability ensures that **every significant piece of data (resource)** in our system can be reached via a **unique, stable URI**.

- **Implementation**  
  We use **public UUIDs** (keys) for all resources.  
  This prevents internal database ID leakage and ensures that URIs remain permanent and unique even if the underlying storage changes.

- **Example**  
  To access a specific chat:  

  `GET /api/v1/chats/550e8400-e29b-41d4-a716-446655440000/`


## 2. Uniform Interface

Our API follows standard **HTTP conventions**, so any client can understand how to interact with resources just by looking at the HTTP method.

| Method   | Purpose                              | Example Use Case                          |
|----------|--------------------------------------|--------------------------------------------|
| `GET`    | Retrieve data (safe, no side effects) | Fetch message history of a chat            |
| `POST`   | Create new resources                 | Register a user, add message to a chat     |
| `PUT`    | Replace/update existing resource entirely | Edit complete user profile              |
| `DELETE` | Remove a resource                    | Delete an entire chat thread               |

## 3. Statelessness

The server **does not store any client-specific context** (no sessions).

- **Implementation**  
Every request is completely independent and must contain **all necessary information**, most importantly the **JWT** in the `Authorization` header.
`Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

- **Benefit**  
Horizontal scalability becomes straightforward —any server instance can handle any request as long as it receives a valid token.

## 4. Connectedness (HATEOAS)

Clients should be able to **discover related resources** from the current response instead of hard-coding URLs.

- **Example**  
When retrieving a user profile:

<!-- ```json
{
  "user_key": "550e8400-e29b-41d4-a716-446655440000",
  "email": "alice@probot.com",
  "username": "alice",
  "is_active": true,
  "created_at": "2023-10-05T15:48:00Z",
  "links": [
    {
      "rel": "self",
      "href": "/api/v1/users/550e8400-e29b-41d4-a716-446655440000/"
    },
    {
      "rel": "chats",
      "href": "/api/v1/users/550e8400-e29b-41d4-a716-446655440000/chats/"
    }
  ]
} -->

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


