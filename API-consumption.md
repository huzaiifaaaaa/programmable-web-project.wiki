# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
ProBot Client is a single-page web application (React + Bootstrap) that provides a ChatGPT-style chat interface for the ProBot REST API. The goal of the application is to make the ProBot AI conversation API accessible to any user through a browser, without requiring any technical knowledge or use of tools like curl or Postman.

A user would want to use this application to have natural, real-time AI-powered conversations through a clean and familiar interface. The client supports creating and managing multiple chat sessions, switching between different Gemini AI models, and reviewing previous conversations — all in one place.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

### Functionality Provided by the RESTful API

The client consumes the following ProBot API resources:

| Resource  | Method | Endpoint                                      | Purpose                                      | Auth |
|-----------|--------|-----------------------------------------------|----------------------------------------------|------|
| Auth      | POST   | `/api/v1/signup/`                             | Register a new user account                  | No   |
| Auth      | POST   | `/api/v1/login/`                              | Authenticate and receive a JWT token         | No   |
| Chats     | GET    | `/api/v1/users/<user_key>/chats/`             | Load all chats for the logged-in user        | Yes  |
| Chats     | POST   | `/api/v1/chats/`                              | Create a new chat session                    | Yes  |
| Chats     | DELETE | `/api/v1/chats/<chat_key>/`                   | Delete a chat session                        | Yes  |
| Messages  | GET    | `/api/v1/chats/<chat_key>/messages/`          | Load message history for a chat              | Yes  |
| Messages  | POST   | `/api/v1/chats/<chat_key>/messages/`          | Send a message and receive an AI reply       | Yes  |

---

### Use Case Diagram


```
                    ┌──────────────────────────────────────────────┐
                    │              ProBot Web Client                │
                    │                                              │
 ┌──────────┐       │  ┌──────────────────────────────────────┐   │
 │          │───────┼─▶│ UC1: Register a new account          │   │
 │          │       │  │      POST /api/v1/signup/            │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC2: Log in with email and password   │   │
 │          │       │  │      POST /api/v1/login/             │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC3: View all chat sessions           │   │
 │          │       │  │      GET /api/v1/users/<key>/chats/  │   │
 │          │       │  └──────────────────────────────────────┘   │
 │  User    │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC4: Search chats (client-side)       │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC5: Create a new chat session        │   │
 │          │       │  │      POST /api/v1/chats/             │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC6: Open a chat and view messages    │   │
 │          │       │  │      GET /chats/<key>/messages/      │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC7: Send a message to AI             │   │
 │          │       │  │      POST /chats/<key>/messages/     │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC8: Select AI model for response     │   │
 │          │       │  │      (model_key param in POST body)  │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 │          │───────┼─▶┌──────────────────────────────────────┐   │
 │          │       │  │ UC9: Copy a message to clipboard      │   │
 │          │       │  │      (client-side, no API call)      │   │
 │          │       │  └──────────────────────────────────────┘   │
 │          │       │                                              │
 └──────────┘───────┼─▶┌──────────────────────────────────────┐   │
                    │  │ UC10: Delete a chat session           │   │
                    │  │       DELETE /chats/<chat_key>/      │   │
                    │  └──────────────────────────────────────┘   │
                    │                                              │
                    └──────────────────────────────────────────────┘
```

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---


The client follows a ChatGPT-style layout with a persistent collapsible sidebar and a main conversation area.

**Screen 1 — Login / Sign Up**
```
┌─────────────────────────────────────┐
│                                     │
│           ⚙  ProBot                 │
│    AI-powered conversation          │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Email address               │   │
│  │ [you@example.com          ] │   │
│  │                             │   │
│  │ Password                    │   │
│  │ [********************     ] │   │
│  │                             │   │
│  │  [      Sign In           ] │   │
│  └─────────────────────────────┘   │
│                                     │
│    Don't have an account? Create    │
└─────────────────────────────────────┘
```

**Screen 2 — Main Layout (sidebar open)**
```
┌──────────────┬──────────────────────────────────────────┐
│ ⚙ ProBot  ✕ │  ⚙ Chat 8b5dcf89   [Gemini 3 Flash ▼]  │
│              ├──────────────────────────────────────────┤
│ [+ New Chat] │                                          │
│              │                                          │
│ 🔍 Search..  │        ⚙  Start the conversation        │
│              │    Send a message to begin chatting      │
│ ──────────── │                                          │
│ 💬 Chat 8b5d │                                          │
│    25 Apr    │   👤  Hello!                     14:32   │
│              │                                          │
│ 💬 Chat 6d44 │  ⚙  Hi! How can I help?  14:32  □      │
│    24 Apr    │                                          │
│              ├──────────────────────────────────────────┤
│ ──────────── │  [ Type a message...            ] [▶]   │
│ 👤 test user │                                          │
│          [↩] │                                          │
└──────────────┴──────────────────────────────────────────┘
```

**Screen 3 — Sidebar Collapsed**
```
┌────┬──────────────────────────────────────────────────┐
│⚙ ☰ │  ⚙ Chat 8b5dcf89      [Gemini 3 Flash ▼]       │
│    ├──────────────────────────────────────────────────┤
│    │                                                  │
│    │    👤  Hello!                           14:32    │
│    │                                                  │
│    │  ⚙  Hi! How can I help?   14:32   □            │
│    │                                                  │
│[↩] ├──────────────────────────────────────────────────┤
│    │  [ Type a message...                    ] [▶]   │
└────┴──────────────────────────────────────────────────┘
```

**Screenshots of the final client:**

![alt text](<Screenshot 2026-04-26 at 16.18.48.png>)

![alt text](<Screenshot 2026-04-26 at 16.18.53.png>)

![alt text](<Screenshot 2026-04-26 at 16.19.23.png>)

![alt text](<Screenshot 2026-04-26 at 16.19.33.png>)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---


```
         ┌──────────┐          ┌────────────┐
         │  /login  │◀────────▶│  /signup   │
         └────┬─────┘          └─────┬──────┘
              │ on success           │ on success
              │ ◀────────────────────┘
              ▼
   ┌────────────────────────────────────────────────────┐
   │             /chats  (sidebar layout)               │
   │                                                    │
   │  ┌──────────────────┐     ┌──────────────────────┐ │
   │  │  Welcome screen  │     │   /chats/:chat_key   │ │
   │  │  (no chat open)  │     │   (chat open)        │ │
   │  │                  │     │                      │ │
   │  │  [+ New Chat]────┼────▶│  - view messages     │ │
   │  └──────────────────┘     │  - send message      │ │
   │                           │  - select model      │ │
   │  Sidebar:                 │  - copy message      │ │
   │  • click chat ────────────▶                      │ │
   │  • search chats           └──────────────────────┘ │
   │  • delete chat (modal)                             │
   │  • collapse sidebar                                │
   │  • logout ─────────────────────────────────────────┼──▶ /login
   └────────────────────────────────────────────────────┘

Transition rules:
- Unauthenticated users → always redirected to /login
- After login or signup → /chats (welcome screen)
- Click chat in sidebar → loads chat in main area (no page reload)
- Create new chat → immediately opens the new chat
- Delete currently open chat → returns to welcome screen
- Logout → /login
```

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

The ProBot Client is implemented as a React single-page application. All HTML is served as static files. No server-side HTML generation is used. The client communicates with the ProBot API entirely through JavaScript (Axios) using JSON.

**Tech stack:**
- React 18 (Create React App)
- React Router v6 (client-side routing)
- React Bootstrap + Bootstrap 5 (UI components)
- Axios (HTTP client with JWT interceptor)
- react-markdown (Markdown rendering for AI responses)
- react-toastify (toast notifications)
- react-icons (icon library)

**Key implementation details:**
- JWT token stored in `localStorage` and attached to all requests via an Axios interceptor
- Global auth state managed via React Context (`AuthContext`)
- All API calls centralised in `src/api/probot.js`
- Protected routes redirect unauthenticated users to `/login`
- Each conversation from the API is expanded into two message bubbles (user request + AI response)
- Markdown in AI responses rendered with `react-markdown` including code block styling
- Shift+Enter for multiline messages, Enter to send

**Error handling:**

| HTTP Code | User-facing message |
|-----------|---------------------|
| 400 | Field-level error from API response body |
| 401 | "Session expired. Please log in again." |
| 429 | "Rate limit reached. Please wait a moment." |
| 500 | "Failed to [action]. Please try again." |
| Network error | Axios error caught, toast notification shown |

**AI-generated code disclosure:**
The component structure, API client, routing setup, and CSS theme were generated with assistance from Claude Sonnet (Anthropic). All generated code was reviewed, tested, and adapted to match the actual ProBot API response structure by the team.

**Repository:** `/client` — see `README.md` for full setup and run instructions.

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The ProBot Automated AI Interaction Service is a standalone Flask REST API that programmatically consumes the ProBot API without any direct user involvement. It acts as an automated backend client that authenticates itself, creates chat sessions, submits predefined prompts, retrieves AI responses, and stores results locally.

**Goals of the service:**
- Demonstrate that the ProBot API is not limited to interactive user interfaces but can also support backend services and automated integrations
- Enable batch prompt evaluation across multiple tasks and models
- Allow model comparison — sending the same prompt to multiple Gemini models and comparing response quality and speed
- Support scheduled/recurring AI interactions that run automatically at configured intervals

**Why this service is necessary and why using the API directly would be problematic:**

Running batch jobs, scheduled tasks, and model evaluation pipelines directly on the ProBot API server would mix two fundamentally different use cases in the same codebase. Batch and scheduled tasks can be computationally heavy and would degrade performance for interactive users sharing the same server. Additionally, task results, comparison data, and scheduling configurations need their own storage — separate from the ProBot API's user and conversation database. This service isolates all of that in its own process, database, and codebase.

**How it interacts with the API and client:**
1. On startup, it registers a dedicated service account with the ProBot API (`autoservice@probot.fi`)
2. It authenticates and stores a JWT token for all subsequent requests
3. For each task, it creates a temporary chat session, sends the prompt, retrieves the response, stores the result locally, and deletes the chat
4. Results are exposed via the service's own REST API, which the React client or any other consumer can query


---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---


**Communication Diagram:**

```
  ┌──────────────┐          ┌───────────────────────┐          ┌──────────────────┐
  │  API Client  │          │  AutoService (:6000)   │          │  ProBot (:5000)  │
  │ (curl/React) │          │                        │          │                  │
  └──────┬───────┘          └───────────┬────────────┘          └────────┬─────────┘
         │                              │                                  │
         │  POST /api/v1/run/task       │                                  │
         │ ────────────────────────────▶│  POST /api/v1/login/             │
         │  REST / HTTP / JSON          │ ────────────────────────────────▶│
         │                              │  ◀── 200 {token}  REST/HTTP     │
         │                              │                                  │
         │                              │  POST /api/v1/chats/             │
         │                              │ ────────────────────────────────▶│
         │                              │  ◀── 201 {chat_key} REST/HTTP   │
         │                              │                                  │
         │                              │  POST /chats/<key>/messages/     │
         │                              │ ────────────────────────────────▶│
         │                              │  ◀── 201 {response} REST/HTTP   │
         │                              │                                  │
         │                              │  DELETE /api/v1/chats/<key>/     │
         │                              │ ────────────────────────────────▶│
         │                              │  ◀── 200 OK       REST/HTTP     │
         │                              │                                  │
         │  ◀── 201 {result}            │  [stores result in SQLite]       │
         │  REST / HTTP / JSON          │                                  │

  Communication types:
  • Client ↔ AutoService : REST over HTTP, JSON
  • AutoService ↔ ProBot  : REST over HTTP, JSON, Bearer JWT
  • AutoService ↔ SQLite  : SQLAlchemy ORM, local file I/O
```

**Service API endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/health` | Service health check |
| `GET` | `/api/v1/models` | List available AI models |
| `POST` | `/api/v1/run/task` | Run a single automated task |
| `POST` | `/api/v1/run/batch` | Run a batch of tasks |
| `POST` | `/api/v1/models/compare` | Compare models on the same prompt |
| `GET` | `/api/v1/results` | List all results (with filters) |
| `GET` | `/api/v1/results/<id>` | Get a specific result |
| `DELETE` | `/api/v1/results/<id>` | Delete a result |
| `GET` | `/api/v1/scheduled` | List scheduled tasks |
| `POST` | `/api/v1/scheduled` | Create a scheduled task |
| `DELETE` | `/api/v1/scheduled/<id>` | Delete a scheduled task |

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

storage and APScheduler for background scheduled task execution.

**Tech stack:**
- Flask 3.0 (REST API framework)
- Flask-SQLAlchemy + SQLite (local result storage)
- APScheduler (background scheduler for periodic tasks)
- Requests (HTTP client for calling ProBot API)
- Flask-CORS (cross-origin access)
- python-dotenv (environment configuration)
- PyLint (code quality)

**AI-generated code disclosure:**
The service architecture, Flask app factory, SQLAlchemy models, route handlers, and ProBot client were generated with assistance from Claude Sonnet (Anthropic). All generated code was reviewed, tested, and adapted by the team. The `autoservice@probot.fi` service account registration logic and APScheduler integration were implemented and debugged manually.

**Repository:** `/service` — see `README.md` for full setup and run instructions.

---


# Use of AI

---

**Tools used:** Claude Sonnet (Anthropic), Gemini 1.5 Flash (Google)

**How AI was used in this deliverable:**

| Task | Tool | Usage |
|------|------|-------|
| React client scaffolding | Claude Sonnet | Generated component structure, routing, API client, and CSS theme |
| Auxiliary service architecture | Claude Sonnet | Generated Flask app factory, SQLAlchemy models, routes, and ProBot HTTP client |
| README documentation | Claude Sonnet | Generated setup instructions, API tables, and code structure descriptions |
| Wiki documentation | Claude Sonnet | Generated use case diagrams, GUI layout diagrams, and screen workflow |
| ProBot API (Gemini) | Gemini 1.5 Flash | Powers the AI responses in the chat interface |

All AI-generated code was reviewed and tested by the team before inclusion in the repository.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Client Development | Muhammad Huzaifa | 1.5 | 
| Service Development | Muhammad Huzaifa | 1.5 | 
|Client Development Help | Safi Shah | 1.5 | 
| Documentation Review | Safi Shah | 0.5 | 

| Documentation | Muhammad Huzaifa | 1 | 
| Client Development | Zhenfei Sun | 1 | 
