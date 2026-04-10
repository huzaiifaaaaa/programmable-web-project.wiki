# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


https://app.swaggerhub.com/apis/universityofoulu-bc7/pwp-probot-api/1.0.0


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

| Tool | Category | Role | Why Needed | Alternatives |
|------|----------|------|------------|--------------|
| **Ubuntu 22.04 LTS** | Operating System | Base OS for the cPouta virtual machine | Stable, secure Linux environment with long-term security support | Debian 12, CentOS Stream, Rocky Linux |
| **Python 3.11** | Language | Core programming language for the API | Required for `datetime.UTC` used in the codebase; 3.10 is incompatible | Python 3.12, PyPy |
| **Flask** | Web Framework | Lightweight WSGI framework for building the REST API | Minimal overhead, WSGI-compatible, ideal for REST APIs | FastAPI, Django REST, Node.js/Express |
| **Gunicorn** | Application Server | WSGI server that runs Flask in production with multiple workers | Flask's built-in server is single-threaded and not production-safe; Gunicorn handles concurrent requests with 4 workers | uWSGI, Waitress, mod_wsgi |
| **Nginx** | Web Server | Reverse proxy forwarding HTTP requests on port 80 to Gunicorn on port 5000 | Handles static content, protects Gunicorn from direct exposure, adds request headers | Apache, Caddy, Traefik |
| **Supervisor** | Process Monitor | Manages Gunicorn process — auto-starts on boot, restarts on crash, centralised logging | Without it the API stops on crash or reboot; provides `autostart`, `autorestart` and log management | systemd, PM2, Circus |
| **SQLite** | Database | File-based persistent storage for the application | No separate server process needed; ideal for single-VM deployment | PostgreSQL, MySQL, MongoDB |
| **SQLAlchemy** | ORM | Abstracts database interactions for the Flask app | Decouples app logic from the database engine; allows future migration to PostgreSQL | Peewee, raw SQL, Django ORM |
| **pip + venv** | Package Manager | Manages Python dependencies in an isolated environment | Prevents conflicts between system and app packages; dependencies pinned via `requirements.txt` | Poetry, Pipenv, conda |
| **CSC cPouta** | Cloud Infrastructure | Provides the VM, public floating IP, and network security groups | Dedicated VM with full root access and configurable networking required for custom server setup | AWS EC2, GCP, Azure VM, DigitalOcean |

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

We used Claude Code to assist in generating the documentation. The AI generated documentation was reviewed and validated, based on the code that had been provided to Claude. For deployment Claude was used to generate and validate the deployment configurations (nginx, supervisor).

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API Documentation & Hosting on Swagger | Muhammad Huzaifa | 1 hr| 
| Documentation Validation| Muhammad Huzaifa | 0.5 hr | 
| Deployment | Muhammad Huzaifa | 2 hr | 
