# Sprint 1
| Date    | Start Time | Duration
| -------- | ------- | -------  |
| [January 11, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-11-2026)  | 19:00 | 90 mins
| [January 13, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-13-2026)  | 12:30 | 15 mins
| [January 19, 2026](https://github.com/Co-App-Team/.github/wiki/Meeting-Minutes#january-19-2026)  | 19:00 | x mins



## Meeting Notes: 

### January 11, 2026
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

### January 13, 2026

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

### January 19, 2026


