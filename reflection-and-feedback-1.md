# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---

Muhammad Huzaifa

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

The API works well, but there are few things that can be improved:

1. The database (SQLite) is simple to use, but it is not really suitable if multiple users are sending requests at the same time. A better db (e.g., PostgreSQL) can be used in production environment as it can handle concurrent connections and is more reliable.

2. The api's authentication mechanism, now token expire after a fixed time and the user gets logged out. A better approach would be to refresh tokens, this way the session stays alive without asking the user to log in again.

3. The client could be smarter about the responses. I would add the ability to regenerate a response if the user is not happy with it.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

I learned the following:

- Learned how to properly structure the project directory —separating files into routes, models, extensions
- Learned about linting tools like PyLint
- Learned better python coding practices, writing docstrings for functions

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

Overall, working on this project was a great experience, learned alot from development to deployment! Most difficult part  was getting all the pieces to work together, when API was built it was manageable, but once client and the auxiliary service was added there were many more things that could go wrong. A small change in the API could break the client.

The easiest part was the Flask itself. After understanding the structure, adding new endpoints was straightforward.

The deployment part was challenging. I had worked previously with Azure, but deploying on cPouta was a new experience, getting comfortable with the platform took alot of time.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course was well structured and was easy (atleast for me). AI tools assisted alot throughout the course.

I would suggest to use more advanced technologies (e.g., Java, PostgreSQL, Azure...). Deployment part was difficult, a session on this would have helped alot. The exercises were helpful, especially the ones on hypermedia and API design.


---

# Use of AI

**AI is forbidden in this section**

