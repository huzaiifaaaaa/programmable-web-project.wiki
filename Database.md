# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

The database is designed to support a multi user and multi model AI chat environment. It manages user identities, access permissions (roles), available AI engines (models), and the hierarchical structure of threads.

### Model 1: `UserRole`

**Description:** Defines the authorization levels within the system (e.g., Customer vs. Admin).

| Name        | Type    | Restrictions      | Description                         | Characteristics | Relations |
|------------|---------|-------------------|-------------------------------------|-----------------|-----------|
| role_id    | Integer | Unique, > 0       | Internal primary identifier         | Primary Key     | PK        |
| role_name  | String  | Max 50 characters | Name of the role (e.g., Customer)   | Not Null        | —         |
| description| String  | Max 255 characters| Summary of role permissions         | Optional        | —         |

### Model 2: `User`

**Description:**  Represents the individuals who interacts with the API.

| Name        | Type     | Restrictions        | Description                         | Characteristics        | Relations |
|------------|----------|---------------------|-------------------------------------|------------------------|-----------|
| user_id    | Integer  | Unique, > 0         | Internal primary identifier         | Primary Key            | PK        |
| user_key   | String   | 36 characters       | Public UUID for external lookups    | Unique, Default        | —         |
| user_role  | Integer  | Valid role_id       | The permission level assigned       | Not Null               | FK (user_role.role_id) |
| name       | String   | Max 100 characters  | Full name of the user               | Not Null               | —         |
| email      | String   | Valid email format  | Unique login identifier             | Unique, Not Null       | —         |
| password   | String   | Max 255 characters  | Secure hashed credential            | Not Null               | —         |
| is_active  | Boolean  | True / False        | User status flag                    | Default: True          | —         |
| created_at | DateTime | ISO 8601            | Timestamp of registration           | Default: Now           | —         |


### Model 3: `Models`

**Description:**  Stores metadata for the various AI engines used to generate responses.

| Name       | Type     | Restrictions        | Description                         | Characteristics | Relations |
|-----------|----------|---------------------|-------------------------------------|-----------------|-----------|
| model_id  | Integer  | Unique, > 0         | Internal primary identifier         | Primary Key     | PK        |
| model_key | String   | Max 50 characters   | Technical name (e.g., `gpt-4o`)     | Unique, Not Null| —         |
| added_at  | DateTime | ISO 8601            | When the model was registered       | Default: Now   | —         |
| is_active | Boolean  | True / False        | Availability of the model           | Default: True  | —         |

### Model 4: `Chat`

**Description:**  A logical container representing a unique chat thread or session created by a user.

| Name        | Type     | Restrictions        | Description                         | Characteristics | Relations |
|------------|----------|---------------------|-------------------------------------|-----------------|-----------|
| chat_id    | Integer  | Unique, > 0         | Internal primary identifier         | Primary Key     | PK        |
| chat_key   | String   | 36 characters       | Public UUID for the chat session    | Unique, Default | —         |
| user_id    | Integer  | Valid user_id       | Owner of the chat thread            | Not Null        | FK (users.user_id) |
| updated_at | DateTime | ISO 8601            | Last time the chat was modified     | Auto-update    | —         |
| created_at | DateTime | ISO 8601            | When the chat was started           | Default: Now   | —         |

### Model 5: `Conversation`

**Description:** Represents the actual "exchange" of message, storing both the user's request and the AI's response.

| Name              | Type     | Restrictions        | Description                         | Characteristics | Relations |
|------------------|----------|---------------------|-------------------------------------|-----------------|-----------|
| conversation_id  | Integer  | Unique, > 0         | Internal primary identifier         | Primary Key     | PK        |
| conversation_key | String   | 36 characters       | Public UUID for the message pair    | Unique, Default | —         |
| chat_id           | Integer | Valid chat_id       | The parent thread of this message   | Not Null        | FK (chats.chat_id) |
| model_id          | Integer | Valid model_id      | The engine that generated the reply | Not Null        | FK (models.model_id) |
| request           | Text    | Not Null            | The user's input prompt             | —               | —         |
| response          | Text    | Not Null            | The AI's generated output           | —               | —         |
| created_at        | DateTime| ISO 8601            | Timestamp of the exchange           | Default: Now   | —         |


## ERD:
![alt text](<Programmable Web - ERD.png>)

##### Tool: Lucidchart
##### Link: https://lucid.app/lucidchart/8ca43a70-713c-4870-9d59-ed5cb9dca28c/edit?viewport_loc=-254%2C-1289%2C2206%2C1225%2C0_0&invitationId=inv_1e8721ff-fdb8-4ae0-b1b8-8b15b54b2903 

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

Tools used: Google Gemini

- Formatting and creation of tables in Markdown.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|ERD Creation|Muhammad Huzaifa|0.5| 
|Writing code |Muhammad Huzaifa|1| 
|Documentation/Wiki|Muhammad Huzaifa|1| 