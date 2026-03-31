| Date | Start Time | Duration |
|--------|------------|----------|
| **Sprint 1** |  |  |
| [January 11, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-11-2026) | 19:00 | 90 mins |
| [January 13, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-13-2026) | 12:30 | 15 mins |
| [January 19, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-19-2026) | 19:00 | 98 mins |
| [January 26, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-26-2026) | 19:00 | 95 mins |
| **Sprint 2** |  |  |
| [February 02, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#february-02-2026) | 19:00 | 42 mins |
| [February 09, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#february-09-2026) | 19:00 | 50 mins |
| [February 16, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#february-16-2026) | 19:00 | 35 mins |
| [February 23, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#february-23-2026) | 18:30 | 25 mins |
| [March 02, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-02-2026) |19:00 | 36 mins |
| [March 03, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-03-2026) | 12:30 | 20 mins |
| **Sprint 3** |  |  |
| [March 09, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-09-2026) | 19:00 | 50 mins |
| [March 16, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-16-2026) | 19:00 | 35 mins |
| [March 26, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-26-2026) | 10:45 | 75 mins |
| **Sprint 4** |  |  |
| [March 30, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#march-30-2026) | 19:00 | 90 mins |

# Sprint 1

## January 11, 2026
<u>**Tech Stack**</u>

**Frontend**
1. React or Vue? → leaning more towards React

*Side note by Eric: all three linked projects in the [[Course Project document](https://universityofmanitoba.desire2learn.com/d2l/le/content/655209/viewContent/4633316/View)](https://universityofmanitoba.desire2learn.com/d2l/le/content/655209/viewContent/4633316/View) use the same tech stack!*

- Should we consider doing the same? This *may* make setup easier
    - Node + Express, React, MongoDB
- We don’t really have any experience with Mongo but it seems pretty straightforward to use
- No one really has experience with Node + Express so might go with Java + Spring instead
    - Note: Mongo is easy to setup with Spring https://www.baeldung.com/spring-data-mongodb-tutorial

2. If we’re doing React, are we using UI libraries?
    - Yes we should.
        - React bootstrap or Tailwind?

**Backend**
- Java and SpringBoot

**Database**
- MongoDB

<u>**Project**</u>

1. we’re doing Eric’s idea!
    - **Co-App**: web app for all your co-op things
        - See applications, view your scheduled interviews in a calendar
        - Store your resumes/cover letters
        - Keep track of your co-op applications
        - **Embedded latex editor?**
    - Note: our team name is now Co-App

<u>**Miscellaneous**</u>

1. we’re doing 3 repos (frontend, backend, documentation)
2. we’re using Github wiki like [[Text-Savvy](https://github.com/NerdyNomads/Text-Savvy/wiki/Meeting-Minutes)](https://github.com/NerdyNomads/Text-Savvy/wiki/Meeting-Minutes) for meeting minutes
    - meeting minutes (and other documentation required) will be stored in the documentation repo
3. Sprint 1 is due the 31st (?)
4. we’re having a mini meeting after each class + every Monday evening
    - Mondays should work well with everyone (+ considering how most of our work will be done during the weekend)

<u>**Action Items**</u>

1. Should we use Bootstrap or Tailwind?
2. Who wants to be the project manager?
    - this role is different from those who will be leading the meetings
        - role of leading the meetings + taking the meeting minutes will rotate among group members
3. **Bao** will create the organization in Github and set up the backend (Java stuff + CI/CD pipeline)
4. **Niko** will setup the frontend (as well as the dependencies needed)
5. **Eric** will figure out database
    - **Note: database setup is blocked by backend** (that is, until backend is setup, Eric cannot do much [he will though be looking up how to do it and stuff in the meantime]

The following were in the agenda but not thoroughly discussed due to time constraints:

6. Decide code review rules (how many 👍🏻 before a PR is merged in)
7. Decide code branching practices.
8. Decide on commit message conventions.

## January 13, 2026

<u>**Decisions Made**</u>
1. Decided to use React-Bootstrap for frontend
2. Meetings to be regularly held Monday evenings
3. Features and user stories will be collaboratively written in a Google Doc
4. We will have 1 dev and 1 prod db
5. Feature and user story issues will be created in the .github repo, with dev tasks to be created in their respective repository(ies)
6. Meeting minutes to be hosted in the wiki for the .github repository
7. "Agendas" will be made in a Google Doc (that is, we will have a "to discuss" Google Doc which we will throw things into for group discussion, then delete once discussed)

<u>**Action items**</u>
1. Creating a .github repo: @Geet
2. Creating a Google Doc for feature ideas: @Geet
3. Creating a Google Doc for agendas: @Geet
4. Create 2 feature ideas with brief user stories, and put them in a Google doc: @everyone
5. Create a repo and set up a React project for the frontend: @nik
6. Set up husky + prettier + eslint for frontend once repo is made: @Aidan

**For next time:**

7. What do we need to prepare for our TA meeting, and when is it
8. Code review and branching standards
- iirc we had mentioned doing feature branches, a develop branch to merge features into, and a main branch for releases
9. Commit message format

**On hold:**

10. Project manager role

## January 19, 2026

<u>**Questions for TA / Clarifications**</u>

1. Sprint overlap:
   - Sprint 2 items appearing in Sprint 1
   - What will / will not be evaluated during the Sprint 1 evaluation
2. URI / key security:
   - Expectations vs. decisions left up to the team
3. Evaluation rubric “Tasks”:
   - What does “tasks” mean exactly?
   - Likely development tasks, but weekly breakdown is confusing
4. Docker:
   - Do Docker images need to be pushed to Docker Hub?
5. Proposal:
   - Acceptance criteria for user stories?
   - Can the proposal exceed 2 pages?

<u>**Sprint 1 Rubric Checklist**</u>

- Block diagram: **Done?** (verify)
- DTO additions: **need clarification**
- High-level user stories: GitHub issues **Done**
- Meeting minutes: **Done** (in wiki)
- Descriptive commit logs: **Done**

<u>**Task Breakdown & Planning**</u>

1. Need clarification on what “tasks” means (assumed dev tasks)
2. Concern about potentially large number of tasks, below is a proposed approach.

**Proposed approach:**
- Ask TA for clarification
- If dev-task heavy:
  - Each member owns one feature and writes all dev tasks
  - Swap features to catch missing tasks  
  **OR**
  - Assign 1 frontend + 1 backend developer per 2 features

<u>**Repository & Proposal Setup**</u>

1. Proposal must include:
   - Project summary & vision - **Eric**
   - List of technologies - **Niko**
2. Acceptance criteria for user stories:
   - Add if required (pending clarification)

<u>**Deployment**</u>

1. **Geet** will investigate manual one-click deployment
2. Frontend and backend already hosted on **Render**

<u>**Commit Message Convention**</u>

1. Summary (commit title)
2. Detailed information (optional)

<u>**TA Meeting**</u>

- **January 30**
- Last day of sprint

<u>**API Documentation**</u>

1. Documentation to live in backend docs
2. Existing format will be followed

**Error handling approach:**
- Backend generates error codes + messages
- HTTP response body includes error details for frontend use
- Backend uses enums for error codes
- Frontend uses a string file for user-facing messages
- Issues to be created on both frontend and backend to support this
- Frontend maps known error codes to user-friendly messages
- Fallback to backend message if code is unknown

**Example:**
```json
{
  "timestamp": "2026-01-19T22:41:12Z",
  "status": 400,
  "code": "EMAIL_ALREADY_EXISTS",
  "message": "Email already exists",
  "path": "/api/v1/users"
}
```

<u>**API Interface for Upcoming Features**</u>

- Each feature has:
  - 1 frontend developer
  - 1 backend developer
- Responsibilities:
  - Development tasks for that feature and its user stories
  - API documentation
- Reviews via PR with links to dev tasks and API docs

**Feature assignments:**

- **User Authentication** (create account, login, logout, change password)  
  - FE: Aidan  
  - BE: Eric  

- **Log Job Applications** (create, delete, update status, edit details)  
  - FE: Kate  
  - BE: Geet  

- **Application Filter / Search** (company profile, filter by status, sort by date)  
  - FE: Niko  
  - BE: Bao  

**Deadline:** Before next meeting, **Monday, Jan 26 (tentative)**

<u>**Coding / Style Conventions**</u>

- Google Java Style Guide (excluding Javadocs):  
  https://google.github.io/styleguide/javaguide.html

<u>**Branching Strategy**</u>

1. One branch per dev task
2. Branch from `development`
3. Merge into `main`
4. Strategy already documented in contributions markdown file

## January 26, 2026

**Task splitting up.**

- Should we split up work according to feature? E.g. a person takes care of feature 1, while another person works on feature 2?
- Geet suggested that we may not always want to stick to that. A more flexible approach can be used, since some features may have some similar dev tasks; it will be more efficient if someone picks them all up since they are more familiar with them.
- We should decide who does what in the weekly meeting according to what we have done so far and what is coming up next.

**Implementation planning**

We spent the majority of the meeting time to create a tentitive planning together for each week of each sprint. The table was created at the end of Project proposal.

**Rubric for each sprint checking**
- For sprint 1, the only thing we need to complete is the proposal
- We need to complete the testing plan for sprint 2 in the first week of the sprint (include in the table)
- Unit test and integration test can be completed at the same time for the backend, as the way we set up the MongoDB instance for testing using Docker.
- We need to do a presentation in sprint 3. We plan to work on it at the end of sprint 3.

TODO items

- Create backend dev tasks on Github for feature 1 @bao (Done)
- Create backend dev tasks on GitHub for feature 2 @geet
- Create backend dev tasks on GitHub for feature 3 @eric
- Create frontend dev tasks on GitHub for feature 1 @aidan
- Create frontend dev tasks on GitHub for feature 2 @kate
- Create frontend dev tasks on GitHub for feature 3 @nik
- Implement user story 1 for feature 1 for backend @bao (Done)
- Implement user story 2 and 3 for feature 1 for backend @bao
- Finalize and submit presentation @nik (Done)
- Merge PR for API docs for feature 1,2,3 @everyone.
- Add acceptance criteria for features 4 and 5
- Finalize proposal; format it to markdown and upload it on .github repo and submit it on UMLearn
- Update README on the frontend to include a brief introduction about the project
- Update README on the backend to include a brief introduction about the project

# Sprint 2

## February 02, 2026

**Duration:** 42 mins

<u>**Common API & Utilities**</u>

1. **Architecture Discussion:**
   - Discussed the implementation of a "Common" API (initiated by Eric and Niko).
   - **DRY Principle:** We need a central location for utility methods and shared data structures to avoid code duplication across modules.
   - **Cross-Screen Utility:** This allows information to be accessed by multiple screens/controllers without belonging to a single specific collection.
   - *Action:* Review the `common-api` structure currently on GitHub.

<u>**Documentation & Diagrams**</u>

1. **Sequence Diagrams:**
   - Frontend developers will create sequence diagrams for their respective assigned features.
2. **Testing:**
   - Formal testing plans and infrastructure are moved to a later phase once the core implementation is further along.

<u>**Task Assignment & Planning**</u>

1. **Sprint 2 Strategy:**
   - We are assigning tickets for the remainder of the sprint today to provide a clear roadmap.
   - While tasks are assigned for the whole sprint, we have established **guaranteed deliverables** for next week to ensure steady progress.
2. **Backend Team Assignments:**
   - **Bao:** Continuing implementation of Feature 1, plans to complete by the end of next week, though this is a flexible deadline.
   - **Geet:** Taking ownership of all **Feature 2** dev tasks.
   - **Eric:** Taking ownership of all **Feature 4** dev tasks.
   - **Immediate Deliverable for Eric and Geet (Next Week):** All Object Models and DTOs must be completed.
   - **Next Phases:** 1. Services & Controllers -> 2. Final API Integration.
3. **Frontend Team Assignments:**
   - Tasks assigned based on feature ownership.
      - Aidan: Feature 1
      - Kate: Feature 2
      - Niko: Feature 4
   - Set a **two-week deadline** for dev task completion.
   - Reconfirmed the existing branching strategy. Considered feature based branching.

## Febuary 09, 2026

**Length: 50mins**

Sequence diagrams back-end?
- High level back-end modules + database
- No need to go into detail about which services talk to other services

Testing Plan?
- Looks like it would be better near the end of the sprint
- Essentially a report on our roles and how we tested

Integration vs Unit Testing
- Integration: Testing relationships between API, database, services, etc.
- "Testing the API flow from the Login Feature to the User Profile Feature." -> If we do something in API module, does it affect the User Profile Feature
- Proposal: "Pick and choose the features whether we test with real db or between backend modules"

Note from Bao:
- He wrote logic tests using a real DB for unit tests, controller uses mocked DB

Questions for testing:
- Can we just get an "end user" for acceptance tests or do we have to automate it?
- ...

1) We'll look at testing plan next week
2) We'll get our tickets in by Feb 20th

Backend
- Clarification of "username" DTO field to use JWT token instead
- DTO is for transferring data across layers, can have both JWT and DTO concurrently
- Keep both userId and email, but make sure that the user never sees the userId

Think about load balancing now?
- Don't over-do it right now and overoptimize
- Write good code, and if things break when we load test then we fix it later
- 3 requests per second, 20 concurrent users 

Next meeting:
- Feb 19th class time, deadline for all tasks on Feb 19th
- Meet again on monday, Feb 23rd we meet and wrap up the sprint

## Febuary 16, 2026

**Objective**
Keep this week’s meeting brief and end early so everyone can focus on implementation.  
We will meet on **Thursday (during class time)**, with the goal of completing all implementations by that meeting.

---

**Deadlines & Task Assignments**

**1. Sequence Diagrams**

**Deadline:** Before the meeting on **Thursday, Feb 19**

Complete sequence diagrams for all user stories:

- **Feature 1** – Aidan  
- **Feature 2** – Kate  
- **Feature 4** – Nik  

---

**2. Backend Updates to Sequence Diagrams**

**Deadline:** **Monday, Feb 23**

Backend team responsibilities:
- Review text-based sequence diagrams from the frontend team  
- Add high-level backend components (Service and Database layers)  
- Export diagrams as PNG files  
- Push updated diagrams to the GitHub repository  

**Assignments:**
- **Feature 1** – Bao  
- **Feature 4** – Eric  
- **Feature 2** – Geet  

---

**3. Implementation**

**Deadline:** Before meeting on **Thursday, Feb 19**

All feature implementations must be completed before Thursday’s meeting.

---

**4. Testing Plan**

**Discussion Date:** **Thursday, Feb 19**

We will review and finalize the testing plan during the meeting.

---

**5. Acceptance Testing**  

**Deadline:** **Tuesday, Feb 24**

- **Feature 1** – Aidan  
- **Feature 2** – Kate  
- **Feature 4** – Nik  

Frontend team responsibilities:
- Perform testing according to the User Acceptance Test plan  
- Take screenshots of test results  
- Include screenshots in the documentation  
- Push documentation updates to the GitHub repository  

---

**6. Merge to Main Branch** 

**Deadline:** **Wednesday, Feb 25**

All completed and tested features must be merged into the `main` branch.

---

**7. TA Demo**

**Date:** **Friday, Feb 27**

Prepare and conduct the demo for the TA.

---

## Febuary 23, 2026

1. Sprint 2 Progress Updates

Bao & Eric
- Completed Sprint 2 work.

Geet
- Working on Sprint 2 PR and cleanup.
- Responsible for integration tests.

Aidan
- Limited progress due to being busy.
- PR submitted for Feature 1.
- A few items still require approval.
- Needs to complete acceptance testing (planned for today, tomorrow, or later this week).

Kate
- Has not completed acceptance testing.
- Working on PRs for Feature 2 frontend work.

Niko
- Has been busy but plans to resume work after midnight tonight.
- Majority of Feature 4 completed.
- Will be opening a PR soon.
- Remaining work: CRUD review user stories.
- Acceptance tests and testing plan documentation still pending.

2. Goals Before Next Meeting
- Fix deployment issues.
- Complete acceptance tests.
- Finalize testing plan.
- Finish frontend development (Frontend team).
- Complete integration tests (Geet).

3. Questions for Professor
- When is the Sprint 2 deadline?
- What are the unit test expectations for the testing plan document?
- Clarification regarding the March 13 presentation.

---

## March 02, 2026

  

1. Hosting solutions (third party cookie issue)

- Where are we at?

	- On Render, frontend and backend appears as different domains when setting cookies.

	- For it to work, client needs to have third party cookies enabled (some browsers have it disabled by default). So, when being evaluated, we need to ask the TA to enable their third party cookies.

- Another solution: host on Aidan’s domain

	- How much work is it for Aidan?

	- Not much, most of the work has already been done

- Which solution do we go for?

	- Have it on Render for this sprint. In the meantime, Aidan can get it working on his domain. If he gets to successfully, we can transition to using Aidan’s instead.

- Is Render ready for deployment?

	- Yes, just need to be careful with mail servers (?)

- Need to activate paid version on Render starting the day before the deadline and have it up for at least a week

  

2. Updates (+ hard deadlines for any outstanding Sprint 2 work)

- Aidan + Bao + Eric: 100% done

- Geet:

	- still needs to do integration testing (have 2 left): will be done by tonight

	- link dev tasks on Github: low priority, have it done by Tuesday/Wednesday

- Kate:

	-	still needs to connect frontend to backend + do acceptance tests: done by Tuesday

	-	link dev tasks on Github: low priority, have it done by Tuesday/Wednesday

- Niko: 
	- have PRs up that needs to be reviewed + merged in

- ***Everyone: make sure you close your issues before the deadline!***

  

3. Home page

- Will make the job applications page as the home page (at least for now)

  

4. Sprint 3 feature assignment

- Pairs will stay together

	- Feature 3: Eric + Niko

	- Feature 5: Geet + Kate

	- Feature 6: Bao + Aidan

  

5. Need to setup security scanning?

- This is not required until the final sprint so can be put on hold

- The only _new_ thing we need for the next sprint is mutation testing

  

6. Discuss the technique seminar

- Technique seminar is next Thursday (March 12)

- Other teams will be grading us as well

	- So we need to make the presentation as enjoyable as possible

- What exactly do we need to talk about?

1. Tech stack

- Here’s our tech stack. This is why we chose it. This is what we’ve learned from it. If we could do everything all over again, this is what we would do differently.

2. Deployment process

- This is pretty important as deploying is not something we learn in class.

- Maybe spend 7 minutes on it?

- What else can we talk about?

1. Reviewal process (how we review PRs)

2.  Niko having Eric do more API

3. Our 3-repo model

- Pretty important because since we have three repos, we are considered an _organization_ in GitHub, which prevented as from using one of the hosting services

- We need to plan on how we want to tackle the work for the seminar

	- Start assigning tasks by Thursday/Friday

	- Will talk more about it tomorrow end of class

 

7. Bao’s work

- Bao has started working on feature 6

- He will not merge his work to dev. Instead, he will make a temporary branch, which then will be merged to dev once the sprint is over.

---

## March 03, 2026

The team discussed options and has agreed to present the techniques seminar using these 3 topics:
- Our hosting solution
- Our authentication 
- Our project structure (3 repos)

The goal of the seminar (for each topic) should be to discuss the design decisions made, their rationale, and how they have impacted the project. Note that it was mentioned that our goal should be to talk about it from a design perspective, as opposed to talking about the bugs and errors on their own.

For hosting, some decisions to discuss might be:
- The options we considered (onrender, Aidan's server, and any others)
- Why we chose onrender
- How choosing onrender caused mail, third party cookie, and routing issues

For authentication, some decisions to discuss might be:
- The auth options we considered
- Why we chose JWT
- How the JWT flow works 
- CORS issues 

For project structure, some decisions to discuss might be:
- The debate between uni-repo and multi-repo 
- How/why issues and documentation are structured as they are
- How the PR review process goes
- How implementing CI/CD early helped PR review

When discussing task assignment we agreed to map topics based on what people worked on, and to have some people work on slide design and keeping the presentation looking/flowing nicely. Task assignments are as follows:

- Aidan: Hosting and Auth
- Bao: Auth
- Eric: Project structure
- Geet: Hosting
- Niko/Kate: Slideshow

---

# Sprint 3

## March 09, 2026

1. Geet's Assigned Tasks:
- Discussed the plan for refactoring backend exceptions.
- Outstanding tasks:
	- Load testing.
	- Remaining integration tests.
- Reviewed exception standards and DTO validation standards and determined very few changes are actually needed.

2. Team Member Updates

**Aiden**
- Started work on Feature 6.
- Reworked styling on the frontend (approved); Kate to review as well since it affects other pages.
- Added CD pipeline to the frontend (push image to Dockerhub via Actions).

**Bao**
- Feature 6 is 80% complete; API exported for Aiden to test.
- Working on CI integration.
- Ran security analysis; identified ~30 code smells/issues.
- Found a bug: clicking "edit" causes values to disappear.

**Eric**
- Finished starting point for development on Feature 3.
- Code updates may have broken previous features (needs investigation).
- Will be conducting mutation testing.

**Geet**
- Working on load testing and remaining integration tests.
- Finishing the exception refactor.
- Has not started specific feature work yet.

**Kate**
- Has not started working on feature.

**Niko**
- Feature 3 work ongoing.
- Slides finished.
- Moderate rework to frontend design completed.

3. Sprint 2 Retrospective

- **What went well:**
	- Team is ahead of schedule.
	- Backend collaboration worked well.
- **Areas for improvement:**
	- **Deadlines:** Concerns raised regarding setting and following deadlines. If a deadline is missed, communication is required immediately rather than waiting.
	- **PR Scoping:** Pull Requests should be smaller and better scoped.
	- **CI Stability:** CI runner issues caused delays; merges to main should happen a few days prior to deadlines.
	- **Documentation:** Need more review across features by more people for API docs.
- **Action Items:**
	- Add deadline review and revision as a standing item in weekly meetings.

4. Hosting & Third-Party Cookies

- **Issue:** OnRender requires third-party cookies to be enabled for authentication to work correctly.
- **Proposed Solutions:**
	- Switch to a personal server (Aiden) to bypass browser restrictions on third-party cookies.
	- Implement a popup on login warning users to enable third-party cookies if staying on OnRender.
- **Decision:** Most people don't see switching our hosting as vital so the pop option seems ideal.

5. Scope & Feature 7

- Proposal to start Feature 7 now that backend work is progressing.
- Consensus: Mostly "No", prefer to focus on current work quality.
- Action: Ask the professor if implementing additional features will impact marks an look back at this next week.

6. Presentation

- Slides are completed (Niko).
- Concerns raised regarding allowing live testing during the presentation.

7. Questions for Professor

- Do we need to fix all ~30 issues highlighted by the security analysis tool?
- Will implementing Feature 7 help our marks?
- Clarification on live testing during the presentation.

---

## March 16, 2026

Todos:
* Sequence diagrams
* Testing plan
    * Mutation testing needed
* Mutation testing
    * May need to outsource work using others computers
    * Will get framework setup today at least and get back to everyone on what is needed
* Frontend needs to close sonar issues

Niko: 
* Done feature work
* Sequence diagrams and acceptance to do
* Waiting on bug fix from geet but feature is already merged
* 

Bao: 
* Done feature
* Set up sonar scanning
* Waiting on sequence diagram

Eric:
* Feature work done
* Did sonar work
* Starting on mutation testing, not much to do but time consuming to run 

Aidan:
* Done heavy lifting for feature tomorrow 
* Pending approval rest should be done over the week
* Todo: acceptance tests and sequence diagrams

Geet:
* Absent 

Kate:
* Looked at geets pr and left comment 
* Has bug fix PRs out for feature 2
* First feat 5 PR should be up soon

Deadlines:
* Friday is deadline for feature and mutation 
* Monday for sequence diagrams and acceptance tests
* Testing plan by Wednesday

---

## March 26, 2026

### Tasks needed to be done before the end of Sprint 3:
- **Geet**: Need to count the number of unit tests for feature 5 and include in testing plan (Deadline by 2:00pm Thursday)
- There are some merge conflicts from `dev` to `main` and Aidan already resolved that by accepting all from `dev`. **Kate and Nik** need to review the PR to make sure everything is still working before merging to `main`
- Make a release with tag `2.0.0` before the evaluation meeting with TA - **Bao**
- Finalize release doc - **Bao**

### Gemini quota

Since we are using a free tier, we only have the constraint of 20 requests per day and 5 requests per minute. Some potential solutions:
- Need to handle error message properly and show a meaningful message to the user
- Switch to OpenAI: cost is still an issue. Even in the design of the current implementation, it is easy to do that, but team members don't have enough time to do so
- Bring to the paid version when doing a live demo
- In live demo, let students in the class use prod, and we demo in dev
=> Conclusion is we need to handle the error message and throw a meaningful message to the frontend

### Too many requests on the Company Wiki

Because the backend returns 0 average rating for some companies, the frontend needs to fetch reviews of all of those companies to check whether there are no actual reviews or 0 average reviews => Too many requests and slow down the frontend.

Backend team checked the code and realized that the minimum rating allowed is 1, so the frontend can interpret 0 as meaning no review => no need to make many requests.

### Final presentation and live demo
- Demo of the project (~6-7 minutes): Talk about our app, our features, and do a live demo - **Aidan, Kate and Nik share responsibility on this**
- Some other ideas we can talk about:
1. Pagination as optimization, as TA also suggested we talk about this - **Eric**
2. Performance: how scalable is our app, how many requests in maximum can it handle per second/minute? - **Geet**
3. Benefits of setting up CI/CD early: Sonar scan and codecov (good test => the majority of mutations get killed) - **Bao**
4. Compare our UI with UMConnect UI - **Kate** 
5. Compare our feature with UMConnect UI. Try to sell it as perfect complements rather than competitors - **Bao** 

---

# Sprint 4

## March 30, 2026

### Bugs

Discussed a bug relating to int overflow errors and how to solve it. Decided to cap the number of positions in an application to some reasonable small number. 

Discussed whether we should be able to have applications be able to go from Applied -> Not applied. Decided to allow the user to do this. 
Discussed how to make this implementation as it requires backend fixes.

Niko finds a bug where interviews still appear in the calendar if you change an interview status from interviewing to not applied

Eric finds a bug where the job description being too long shows an error message about the job title being too long, instead of the description. Niko will fix.

### Sprint 4 tasks

Discussed meeting the rubric for sprint 4, including:
- Making sure coding standards are described in our documentation


### Project presentation

Eric has something to lead with: 
Was looking at stuff today, was realizing for this presentation we have 50% of the time to talk about what we built. 2 things:
1. Should focus on a smaller number of things that are high impact/marketing value since 6-7 mins fills up fast
2. Should focus on making the demo AS SMOOTH AS POSSIBLE. Eric thinks it would be worth the effort to for the demo point prod to a fresh DB instance (clear out prod or make new) with a demo ready config to make things go smoothly. He has a list of the things it would probably need. This should be set up in collaboration with whoever is doing the demo so all the pieces are there. 

Niko agrees 

We discuss options for clearing the prod DB.
Bao likes the idea of having a demo specific DB. 
We seem to all agree with this approach, Eric has already made the demo instance.

#### Project Demo

Bao thinks for the demo the best presenters would be the frontend people. 

Aidan talks about presenting it as a user experience focus going through all of the steps of using the app to show all the features.
Niko loved this and wants to do a skit. 

Bao raises concerns about AI quotas, thinks we should do the AI stuff first so we don't run out of quota. Makes sense in the application use case flow. 

Eric says we should probably be safe if we don't let the class see the URL, should try to find a way where we can do the demo purely based on what the best flow is. General agreement. 

Eric wants to create an account using the noreply email to use for the demo 
Eric has redeployed prod pointing to the demo DB 

Niko asks if he can do the demo, he really wants to. 

Eric says he wants to be involved in the demo
With feature organization Eric thinks the best way to do the demo might be with 2 different types of user. One who is just getting started and one who has been using it (things like filtering)

Eric says we should move to talking about the non-demo

#### Non-demo part of presentation

6-7 mins for this
Eric says we should come up with 2-3 important things to focus on that make us look good and present our project well. 
We learnt from our last presentation that we can't talk about everything, we need to scope appropriately.

Bao talks about the work he did in the final presentation script doc regarding CI/CD and suggests using his point about UMConnect as a conclusion.

Eric thinks we did a good job on:
- testing 
- CI/CD

We're thinking the demo is more the "pitch" and the dev process is more about how we did it all. 

Discussing ideas for what to talk about, no one has great inspiration
Bao likes talking about CI/CD and security scanning, might have been good to do security scanning earlier so we didn't build them up over time. 

We agreed to agree on preliminary topics before leaving this meeting.

Eric reiterates his concerns about presenting the project in a negative light because being rated by our peers.

Niko likes Bao's idea for security scanning and CI/CD, Eric agrees.
Friday is Good Friday, TA meeting will still happen lol.

We could talk about testing, but we feel like it would just be "oh look at this big number of tests and how big it is" 

It was suggested we talk about scalability which we could wrap pagination into.
Niko votes for scalability 
Concerns are raised about how much we would actually have to talk about with regard to scalability.

We can talk about how we were well organized and kept on top of things, generally good development process.

Agreed topic list:
1. CI Security Scanning 
2. Scalability
3. Development process/organization 

### Task Assignment

Niko proposes a task split of:
- Frontend demo
- Backend rest of presentation

but Eric wants to work on the demo.

Aidan says he can hop on demo work making a 3/3 split 

Final task breakup is:
- Demo: Niko, Eric, Aidan
- Dev process: Kate, Bao, Geet

Kate says she wants to be part of the demo 
Bao and Geet propose doing the meme with Bao, Niko loves it

Geet volunteers to do the section on scalability and performance 
Bao says he can wrap testing into the CI section 
Kate will do the development process section 

Action items
- @kate Set limit on number of positions for a posting
- @geet Make it so users can go from Applied to not applied for an application
- @nik @geet @kate The bug where you go from interviewing to not applied and the interview still shows up in the calendar
- @nik will fix the error message for job descriptions being too long in the experience form
- @geet Do the section of the presentation on scalability and performance
- @bao has done the CI/security and can wrap testing into it
- @kate Do the section of the presentation on development process/organization
- @aidan @nik @eric will meet to discuss the demo


