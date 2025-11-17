# Retrospective 1

> What should we continue to do (best practices)?

* In the initial phase, we successfully solidified a clear vision of what SERCONN aims to be. It's crucial that we stay focused on this goal, as it guided the construction of the basic search functionality and allowed us to make consistent decisions. The willingness to propose and discuss ideas was fundamental in defining the app's first view. This proactivity must be a constant, as it allows us to explore new functionalities (like chat or payments) creatively and agilely. 

> What should we start doing (process improvements)?

* While informal communication was useful, it's time to formalize it. We need to start keeping the Product Owner (professor) more updated on our progress to receive their feedback and ensure we are aligned with expectations. Project documentation and key decision-making (like choosing the database) were done a bit late. We must start documenting continuously, logging diagrams and design decisions as we go. This will prevent a future workload and ensure knowledge is shared effectively.

> What should we stop doing (process problems and bottlenecks)?

* We have postponed some decisions, such as defining the final architecture, which could have delayed implementation. We must stop procrastinating on these critical decisions to avoid bottlenecks in the future. By focusing on basic functionality, we didn't plan enough for how we would integrate the next features (profiles, dashboard). We must stop working only on the immediate and start planning how new components will fit into the app's overall architecture.

# Retrospective 2

> What should we continue to do (best practices)? 

* We should continue to maintain fluid communication and a positive team environment. Our open communication is key to solve doubts quickly and provide mutual support. It is essential to maintain the good team atmosphere and continue valuing everyone's ideas, which fosters creativity and collaborative problem-solving. We must maintain this spirit to explore new functionalities and optimizations that improve the final product. The initiative to suggest innovative ideas for the project has been a great asset. 

> What should we start doing (process improvements)?

* It's crucial to start organizing tasks in a more structured and timely manner. We should use the GitHub's Kanban board strictly to assign tasks, set realistic deadlines, and track progress more effectively. To improve code quality, we must start adopting clear standards. This includes better code documentation, following a consistent format for commit messages, and unifying how we structure views, models, and other components. This will make the code more readable and easier to maintain in the long run.

> What should we stop doing (process problems and bottlenecks)?

* We must stop postponing important discussions and the start of tasks. Complications in communication and inefficient task development sometimes cause bottlenecks. Addressing these problems proactively is vital to maintaining an optimal workflow and avoiding delays. We should avoid starting to code without having defined the logic and format beforehand. Poor coding practices, such as a lack of standardization, make teamwork and the integration of functionalities difficult. Prior to planning allows us to work more cohesively and efficiently.

# Retrospective 3

> What should we continue to do (best practices)?

* Continue the cycle of iterative improvement for each functionality. The team’s habit of polishing features after initial implementation—fixing UI rough edges, tightening validation, and refining acceptance criteria—has noticeably raised product quality and reduced rework during later sprints. Keep running short usability checks after each minor release and acting on the feedback: it shortens the feedback loop and prevents small issues from becoming large UX debts. Maintain the practice of demoing increments in the sprint review so everyone sees the same behavior and can give targeted feedback.

> What should we start doing (process improvements)?

* Start documenting every new element added to the codebase and product surface immediately and in a standard place (wiki, docs/ folder, changelog). Each pull request should include a short “what I added” + “how to test it” note. For technically ambiguous or risky features (for example, payments), begin investing time in structured pre-implementation research: short spike tasks that produce a one-page feasibility note with API options, security considerations, and estimated effort. That note must be reviewed by at least one other developer before any implementation begins. This will reduce wasted time on dead-end PoCs and make decision-making transparent.

> What should we stop doing (process problems and bottlenecks)?

* Stop making code changes in isolation without informing the team or opening a pull request. Unshared work creates integration surprises, duplicated effort and hidden merge conflicts. From now on, every change that affects shared modules must be pushed to a feature branch and at minimum documented in the sprint board; urgent fixes still require a brief message on the team channel. Also stop postponing documentation until “later” — that later never comes, and the cost of retroactive documentation is far higher than a 10–15 minute note at commit time.

# Retrospective 4

> What should we continue to do (best practices)? 

* Continue with the rigorous QA and acceptance checks introduced during the last sprints: the end-to-end acceptance checklist for each release, and the habit of running UX acceptance on the staging environment. Keep the policy of demoing real flows (registration → booking → confirmation) in the sprint review; those demos surface integration problems early. Maintain the team’s open communication style and willingness to propose fixes rather than blame — it’s the cultural glue that kept the project moving through technical blockers.

> What should we start doing (process improvements)?

* Start formalizing code quality and security practices: require at least one code review for every pull request, enforce a small set of linting rules, and add basic unit tests for critical modules (availability filtering, booking lifecycle, authentication and the face-recognition validation). Establish a lightweight security checklist for features that touch user data (face images, payments) — privacy/consent language, storage encryption, retention policy and minimal access controls — and make sign-off from a designated team member mandatory before deployment. Introduce a bi-weekly refinement session where the team grooms the backlog, splits large items into testable tasks, and estimates effort; this will reduce last-minute scope creep.

> What should we stop doing (process problems and bottlenecks)?

* Stop accepting ad-hoc hacks to reach the demo at the expense of maintainability. Quick-and-dirty fixes increase technical debt and slow down future development. Stop delaying integration testing until the end of the sprint; instead, integrate continuously and address merge conflicts as they appear. Finally, stop treating privacy and compliance as post-release concerns. For features that handle sensitive data (face recognition, payments), require explicit documentation of how data is collected, processed, stored, and deleted before the feature goes live.