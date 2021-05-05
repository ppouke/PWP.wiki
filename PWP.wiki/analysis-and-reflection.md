# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



To improve the API we would add profiles for users so it would be possible to keep track of your finished games and scores. There could also be high-score list that would show who is the best Blokus-player.
There could also be separate block collections so users could choose what kind of blocks are included in each game.
We would also add a possibility to spectate a game. This would only need changes in the client as our API already has possibility to just view game state without participating.
Some automation could be added. For example when player does not have any possible moves left they would be automatically kicked off from the game or turned into spectator.
Adding round timer would make it impossible to stall the game as you would lose if you didn't place a block during certain time frame.



## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



The project subject wasn't necessarily the best choice of application for the RESTful-api. It could be made simpler using some other architecture type, for example RPC.
The API design could have been done more thoroughly before starting implementing the database or the the API itself. We had to go back to edit both the design and the database multiple times as we noticed some errors we had made during the design phase.




## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



Most time consuming and the hardest part of the project was implementing and testing the RESTful API. Even though we didn't have that many resources the interactions between them were pretty complicated. This resulted into lots of trial and error. Thus testing had to be very meticulous it took lots of time and effort to reach adequate coverage.
The relationships in the database also provided some hardships as we changed the design after the initial implementation and we had to restructure almost everything in the database.

Easiest part was creating the client UI and communication with the server as the API was quite straightforward to use.



## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

The deadline system of the course was good and should not be changed. It kept the students on track and the workload never became too overwhelming.
We felt that the database implementation should have been done only after we had finalized our API-design as we had to do multiple changes on the database afterwards.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Juho Kalliokoski|2h| 
||Elmeri Uotila|2h| 
||Sakaria Pouke|2h| 
|||| 
|||| 
