<html><body>
<!--StartFragment--><html><head></head><body><h1>Sprint 0 Planning Meeting</h1>
<h2>Sprint Cadence</h2>

  | Week 1 | Week 2 | Week 3
-- | -- | -- | --
Monday | Sprint Planning 1200 - 1400 | Stand-up(date) | Stand-up(date)
Tuesday |   |   |  
Wednesday | Stand-up(date) | Stand-up(date) | Stand-up(date)
Thursday |   |   |  
Friday | Stand-up(date) | Stand-up(date) | Stand-up(date)


<p><strong>MISSING:</strong></p>
<ul>
<li>Retrospective (week 3)</li>
<li>Backlog refinements (week 2)</li>
<li>Demo (week 3)</li>
<li>Product Manager – Email update (week 3)</li>
<li>Team Dinner (?)</li>
</ul>
<hr>
<h1>SPRINT 0 PLANNING - MEETING AGENDA - scrumIt</h1>
<p><strong>Duration:</strong> 2 hours
<strong>When:</strong> February 16, 2026
<strong>Where:</strong> Maker's Space
<strong>Sprint 0 Scrum Master:</strong> Elizabeth Cassibry
<strong>Attendees:</strong> Elizabeth, Adji, Sofia, Bruno, Atul, Jishnu</p>
<hr>
<h2>PRE-MEETING</h2>
<ul>
<li>Complete Team Skills Self-Assessment</li>
<li>Review potential datasets and be ready to present your top choice</li>
<li>Review the Scrum Primer reading from DSA Session 1: https://scrumprimer.org/scrumprimer20.pdf</li>
<li>Review our GitHub repository</li>
</ul>
<hr>
<h2>MEETING GOALS</h2>
<p>By the end of this meeting, we will have:</p>
<ul>
<li><strong>Big Picture</strong> - What are we building and why?</li>
<li><strong>Dataset Selected</strong> - What data will we analyze?</li>
<li><strong>Sprint 0 Goal Defined</strong> - What will we accomplish in the next 3 weeks?</li>
<li><strong>High-Level Roadmap</strong> - What are the major phases of our project?</li>
<li><strong>Initial Backlog Created</strong> - Key tasks for Sprint 0
<ul>
<li>15-20 key tasks identified, prioritized</li>
</ul>
</li>
<li><strong>Team Workflows Established</strong> - How will we work together?</li>
</ul>
<hr>
<h2>PART 0: FOUNDATIONS (~10 min)</h2>
<h3>0.1 Overview &amp; Introductions</h3>
<ul>
<li>Review Agenda</li>
<li>Quick Review of Google Sheets Data</li>
</ul>
<h3>0.2 Project Overview</h3>
<p><strong>Project requirements</strong></p>
<p>We are creating an interactive web application (not just a script) that analyzes dataset, i.e., a mini data science platform where users can interact with a dataset through a web interface to derive answers to specific questions.</p>
<ol>
<li>
<p><strong>Web Framework:</strong> Flask is a Python web framework used to create a website with pages, forms, and interactive elements. This will make our work accessible through a URL and not command line.</p>
</li>
<li>
<p><strong>Complete Data Pipeline:</strong></p>
<ul>
<li>Data ingestion (loading/uploading datasets)</li>
<li>At least 20 variables</li>
<li>Exploratory Data Analysis (EDA) - summary statistics, data cleaning, understanding the data</li>
<li>Visualizations - charts and graphs that users can interact with (filter, zoom, change parameters)</li>
<li>Machine learning - train models and show predictions/results</li>
</ul>
</li>
<li>
<p><strong>From-Scratch ML Implementation:</strong> we must implement at least one ML algorithm ourselves without using scikit-learn, TensorFlow, etc. for the core algorithm. Examples: k-means clustering, linear regression, decision trees, k-nearest neighbors. We can use libraries like NumPy for math operations, but the algorithm logic must be OURS.</p>
</li>
<li>
<p><strong>The Real Focus: Software Engineering</strong></p>
<ul>
<li>Grades depend primarily on how well we build the software:
<ul>
<li>System Design: Clean architecture, separation of concerns, modular code</li>
<li>Efficiency: Optimized code, appropriate data structures and algorithms</li>
<li>Development Standards: Code reviews, version control (Git), testing, documentation</li>
</ul>
</li>
<li>Drew cares more about whether we write clean, maintainable, well-tested code than whether our ML model has perfect accuracy (but we should still strive for both).</li>
</ul>
</li>
</ol>
<blockquote>
<p><strong>Jishnu</strong> – How will we be able to work with ML.</p>
<p><strong>Sofia</strong> — we need to focus on Data exploration and Software engineering (structure, architecture, planning) aspects first, and then implement ML in our later sprints.</p>
</blockquote>
<h3>0.3 Sprint 0 Context</h3>
<p><strong>What is Sprint 0?</strong></p>
<ul>
<li>Technically last week was week 1, this is week 2 / 3</li>
<li>Foundation sprint focused on discovery and setup, not building and visualizing</li>
</ul>
<p><strong>Why Sprint 0 is different:</strong></p>
<ul>
<li>More exploration, less execution</li>
<li>More learning, less pressure</li>
<li>Setting ourselves up for success in Sprints 1-3</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> Everyone Understands Sprint 0's Purpose</p>
</blockquote>
<hr>
<h2>PART 1: WHAT (~40 min) - Big picture focused</h2>
<h3>1.1 Dataset Selection</h3>
<p>Each person presents their dataset (~3 min each)</p>
<ul>
<li>Dataset name &amp; source</li>
</ul>
<p><strong>Sofia:</strong></p>
<ul>
<li>Feasibility and interest was the goal</li>
<li>Twitter notes: personal information, notes on misinformation, rankings of notes</li>
<li>Predict which users are most reliable</li>
<li>Could be fun, but if we wanted to be part of our portfolio, it may not be the best.</li>
</ul>
<p><strong>Adji:</strong></p>
<ul>
<li>University Student Enrollment Data</li>
<li>Internet Quality</li>
<li>Market Research</li>
<li>University Student Performance</li>
<li>Predict pass / fail</li>
</ul>
<p><strong>Atul:</strong></p>
<ul>
<li>Social-science specific - India</li>
<li>may be reasonable / india-specific examples</li>
<li>require a lot of cleaning and heavy coding</li>
<li>It is government so it does have specific structure</li>
<li>Time used dataset</li>
<li>Talks about women working for 24 hours and what they do in their 24 hrs, and predicts health situations based</li>
<li>Periodic Labor Force Survey Data (PLFS) – what people do for 12 months, employment vs unemployment, what communities are interested in what type of employment, genders, social structures, geographic</li>
<li>National Family Health Survey – diseases, etc, that they might have.</li>
</ul>
<p><strong>Jishnu:</strong></p>
<ul>
<li>Labor Market:
<ul>
<li>EULFS - they only have macro data, and we have to apply for the data</li>
<li>PLFS Data - Personal and household level</li>
</ul>
</li>
</ul>
<p><strong>Bruno:</strong></p>
<ul>
<li>Opinion Polls:
<ul>
<li>Abortion, War, Drugs</li>
<li>Cross reference with political datasets to identify political alignment</li>
</ul>
</li>
<li>OpenSanctions:
<ul>
<li>Track people / companies / etc. that are sanctioned</li>
<li>We could investigate and create a data journalism, and predict who would likely be evading sanctions</li>
</ul>
</li>
</ul>
<h4>DISCUSSION NOTES</h4>
<blockquote>
<p><strong>Sofia:</strong> What is our goal?</p>
<ul>
<li>We want an interactive environment but also one we can make predictable</li>
<li>We need spatial and temporal data.</li>
<li>Aiming for something that is regress-able</li>
</ul>
<p><strong>Jishnu:</strong> Do we want to make something that has causal inference?</p>
<ul>
<li>Less risk if we go with a dataset proposed by drew</li>
</ul>
</blockquote>
<p><strong>Twitter Community Notes:</strong></p>
<ul>
<li>Cons: Privacy?</li>
<li>Pros: Provided by Drew
<ul>
<li>History of user behavior</li>
<li>Data on the notes, what ratings notes receive, the users</li>
<li>Interactive maps</li>
<li>Accuracy ratings</li>
</ul>
</li>
</ul>
<p><strong>OpenSanctions:</strong></p>
<ul>
<li>Cons: API access, maybe some unethical MLs</li>
<li>Pros: Access
<ul>
<li>Data Journal</li>
<li>User: Business Tool</li>
<li>Hertie has a connection to the Founder who can help us out</li>
<li>How would you build the ML</li>
<li>Countries more likely to evade sanctions</li>
<li>How are they evading sanctions</li>
</ul>
</li>
</ul>
<p><strong>PLFS (not proposed by drew)</strong></p>
<ul>
<li>Highs: Interesting take, makes us unique, potentially better predictions</li>
<li>Lows: Time consuming</li>
<li>Comes with codebook</li>
<li>Has at least 20 variables</li>
<li>Government regulated</li>
<li>Academically sound</li>
<li>Unsure about predictions</li>
<li>Only talks about what happens in the past</li>
<li>It happens every year</li>
<li>Size &amp; format</li>
<li>Why it's interesting</li>
<li>Potential visualizations (2-3 ideas)</li>
<li>ML opportunities</li>
<li>Group discussion &amp; vote</li>
</ul>
<h4>Vote</h4>
<p><strong>Twitter Community Notes</strong></p>
<ul>
<li>Atul 1</li>
<li>Sofia 2</li>
<li>Jishnu 2</li>
<li>Bruno 2</li>
</ul>
<p><strong>Open Sanctions</strong></p>
<ul>
<li>Atul 2</li>
<li>Adji 1</li>
<li>Adji 2</li>
<li>Sofia 1</li>
<li>Jishnu 1</li>
<li>Bruno 1</li>
</ul>
<p><strong>PLFS</strong></p>
<blockquote>
<p><strong>OUTPUT:</strong> Dataset decision x 2</p>
</blockquote>
<hr>
<h3>1.2 Big Picture Vision - Backlog</h3>
<p>What do we want to build?</p>
<ul>
<li>Who is our imagined user (data analyst, policy maker, researcher, public, etc?)</li>
<li>What problem(s) are we solving / question(s) are we answering?</li>
<li>What makes this interesting / valuable?</li>
<li>How are we showcasing the data?</li>
<li>What is our vision statement?</li>
<li>What is our "demo day" vision?</li>
<li>What do we want by week 11?</li>
<li>What type of project do we want in our portfolio?</li>
<li>What would make this project "stand out"?</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> Group consensus, rough ideas about our end state, vision statement</p>
</blockquote>
<p><strong>VISION STATEMENT:</strong></p>
<hr>
<h3>1.3 High-Level Project Roadmap</h3>
<p>Brainstorm Major Project Phases that are necessary between now and Week 12. Ex:</p>
<ul>
<li>Data Work</li>
<li>Project Architecture - Sofia</li>
<li>UI</li>
<li>ML Algorithm</li>
<li>Visualizations</li>
<li>Testing</li>
<li>Documentation</li>
<li>Tools</li>
<li>Deployment</li>
<li>Demo</li>
</ul>
<p><strong>Epic Structure. Ex:</strong></p>
<ul>
<li>Foundation &amp; Setup</li>
<li>Sofia - Project Architecture; how we will organize the workflow</li>
<li>UI/UX</li>
<li>Adji - Is this different from visualization? Yes. Different commitment</li>
<li>Data &amp; Pipeline</li>
<li>Visualization Suite</li>
<li>Sofia - should we bunch this with UI/UX</li>
<li>ML Implementation</li>
<li>Polish &amp; Presentation</li>
</ul>
<p><strong>Sprint &lt;&gt; Epics Mapping. - Sprint 1 Planning</strong></p>
<ul>
<li>Sprint 0 (Weeks 1 - 3):</li>
<li>Sprint 1 (Weeks 4 - 6):</li>
<li>Sprint 2 (Weeks 7 - 9):</li>
<li>Sprint 3 (Weeks 10 - 12):</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> High-level roadmap</p>
<p><strong>TASKS:</strong> Refine GitHub Project to mirror roadmap created - @Scrum Master</p>
</blockquote>
<hr>
<h2>BREAK (5 min)</h2>
<hr>
<h2>PART 2: HOW (50 min) - Implementation focused</h2>
<h3>2.1 Product Backlog Creation (50 min)</h3>
<ul>
<li>Brainstorm ALL tasks needed for Sprint 0</li>
<li>Group similar tasks</li>
<li>Identify dependencies</li>
<li>Estimate story points (use Fibonacci: 2, 3, 5, 8, 13)</li>
<li>Decide priority
<ul>
<li><strong>P0</strong> - Absolute highest priority (1/10)</li>
<li><strong>P1</strong> - Must complete in sprint (4/10)</li>
<li><strong>P2</strong> - Would like to complete in sprint (3/10)</li>
<li><strong>P3</strong> - Nice to have, not required (2/10)</li>
</ul>
</li>
</ul>
<h4>Tasks and Groups</h4>
<ul>
<li>Share links - Sofia / Bruno</li>
<li>Invite - Atul</li>
<li>Look at datasets</li>
<li>Backlog</li>
<li>GitHub tasks session</li>
<li>Sprint Cadence</li>
<li>Book a Room for Tomorrow</li>
<li>Pick our dataset</li>
<li>Documentation</li>
<li>Roadmap</li>
<li>Update Backlog - Elizabeth</li>
<li>Share Results - Elizabeth</li>
<li>Documentation Repository - Elizabeth</li>
<li>Meeting Recap - Elizabeth</li>
</ul>
<p><strong>Big Picture</strong></p>
<ul>
<li>What do we want to build?</li>
<li>Who is our imagined user (data analyst, policy maker, researcher, public, etc?)</li>
<li>What problem(s) are we solving / question(s) are we answering?</li>
<li>What makes this interesting / valuable?</li>
<li>How are we showcasing the data?</li>
<li>What is our vision statement?</li>
<li>What is our "demo day" vision?</li>
<li>What do we want by week 11?</li>
<li>What type of project do we want in our portfolio?</li>
<li>What would make this project "stand out"?</li>
</ul>
<p><strong>Infrastructure</strong></p>
<ul>
<li>Build GitHub Repository</li>
<li>Set up Branch Protection Rules</li>
<li>Set up Flask application skeleton</li>
<li>Configure Development Environments</li>
<li>Set up testing framework</li>
</ul>
<p><strong>Data</strong></p>
<ul>
<li>Download and store dataset in repo</li>
<li>Initial data exploration</li>
<li>Data cleaning</li>
<li>Document data schema / structure</li>
<li>Create data loading pipeline</li>
<li>Basic data validation</li>
</ul>
<p><strong>Team structure</strong></p>
<ul>
<li>Team Working Agreement</li>
<li>Definition of Done (DoD)</li>
<li>Communication SOPs</li>
<li>Email Template for Drew</li>
<li>Project Board</li>
<li>Code Style Standards SOP</li>
<li>Code Review SOP</li>
</ul>
<p><strong>First Feature</strong></p>
<ul>
<li>Design basic UI/UX layout</li>
<li>Create one simple visualization</li>
<li>Build Flask route to serve data</li>
<li>Create HTML template for visualization</li>
</ul>
<p><strong>Documentation</strong></p>
<ul>
<li>Write README with setup instructions</li>
<li>Document dataset sources and description</li>
<li>Project Overview document</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> List of Sprint 0 tasks, prioritized</p>
<p><strong>TASKS:</strong> Update Backlog based on 2.1 - @Scrum Master</p>
</blockquote>
<hr>
<h3>2.2 Sprint Backlog Selection (15 min)</h3>
<p>Calculate team capacity</p>
<ul>
<li>Adji:</li>
<li>Atul:</li>
<li>Bruno:</li>
<li>Elizabeth:</li>
<li>Fenja:</li>
<li>Jishnu:</li>
<li>Sofia:</li>
</ul>
<p>Assign out tasks by priority and story points based on capacity</p>
<blockquote>
<p><strong>OUTPUT:</strong> Sprint 0 Backlog</p>
</blockquote>
<hr>
<h3>2.3 Task Decomposition (5 min)</h3>
<ul>
<li>Break down any 8+ point stories into smaller tasks</li>
<li>Identify dependencies</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> Refined Sprint Backlog</p>
</blockquote>
# 2.1 Product Backlog Creation (20 min)

Brainstorm ALL tasks needed for Sprint 0

- Group similar tasks
- Identify dependencies
- Estimate story points (use Fibonacci: 2, 3, 5, 8, 13)
- Decide priority
  - **P0** - Absolute highest priority (1/10)
  - **P1** - Must complete in sprint (4/10)
  - **P2** - Would like to complete in sprint (3/10)
  - **P3** - Nice to have, not required (2/10)

---

## Tasks and Groups

- **Backlog P0** - Elizabeth
  - Adding all tasks to backlog
  - Everyone create personal view
  - Meeting for GitHub Backlog

- **Sprint Cadence P0, 2** - Bruno
  - Poll

---

### Infrastructure

- **Build GitHub Repository P0, 8** - Sofia, Adji
  - Python virtual environment setup, 3
  - Architecture & setup P1, 8
    - Readme, 2
      - V0 draft the readme P3, 5
- **Set up Branch Protection Rules P2, 5** - Elizabeth
- **Set up Flask application skeleton P3, 8** - Elizabeth
- **Set up testing framework P3, 8**

---

### Data

- **Initial data exploration P0, 13** - Everyone
  - All datasets, 8
  - Remind ourselves how APIs work, 5
  - Read documentation on OpenSanction API best practice, 5
- **Data cleaning P2, 8** - Atul, Jishnu
  - Selecting required variables, 5
  - Developing data structure, 5

---

### Team Structure - Elizabeth, Atul, Sofia, Bruno

- **Documentation P0, 13**
  - DoD, 3
  - Team Agreement, 5
  - Backlog Best Practices, 3
  - Coding Best Practices, 3
    - Folder
    - Code Style Standards SOP
    - Code Review SOP
  - Roadmap, 2
  - Data Cleaning Process (Atul), 8
    - API Best Practices & Protocols P2 (Bruno), 5
    - Send an email to OpenSanctions
  - Project Board, 2
  - Sprint Cadence P0, 2
    - Poll
  - Communication SOPs, 3
    - Email Template for Drew, 2
    - Meeting Templates, 2
  - Project Board
    - Write README with setup instructions, 2
    - Document dataset sources and description, 2
    - Project Overview document, 2
    - Develop Team Agreement, 2
    - Review Team Agreement, 2
    - Revise Team Agreement, 2
    - Publish Team Agreement, 2

---

### First Feature

- **Design basic UI/UX layout** - Backlog, 13
- **Create one simple visualization** - Backlog, 13
- **Build Flask route to serve data P3, 8** - Jishnu
- **Create HTML template for visualization** - Backlog, 13
- **Develop ML** - Backlog, 13
<hr>
<h3>2.4 Sprint 0 Goal Definition</h3>
<ul>
<li>Brainstorm: What makes sense for the first 3 weeks?</li>
<li>Draft Sprint Goal</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> Group consensus, sprint 0 Goal</p>
</blockquote>
<p><strong>SPRINT 0 GOAL:</strong></p>
<hr>
<h2>PART 3: TEAM OPERATIONS (20 min) - Process setup</h2>
<h3>3.1 Definition of Done (DoD)</h3>
<p><strong>Definition:</strong> A shared, formal, and transparent checklist of mandatory quality standards that product increment must meet to be considered "done." Ensures consistent quality, prevents technical debt, and provides a clear objective.</p>
<p><strong>Question for Team:</strong> What does "Done" Mean for our work?</p>
<ul>
<li>Modify DoD draft</li>
<li>Vote and approve DoD draft</li>
</ul>
<hr>
<h3>scrumIt DEFINITION OF DONE (DoD)</h3>
<p>A Backlog item is considered "DONE" when ALL of the following criteria are met:</p>
<h4>Code Quality</h4>
<ul>
<li>[ ] Code is written following style guide</li>
<li>[ ] Code is in a feature branch (not <code>main</code>)</li>
<li>[ ] No commented-out code or debug print statements</li>
<li>[ ] Variable and function names are descriptive and meaningful</li>
<li>[ ] Code is properly formatted (use <code>black</code> formatter)</li>
<li>[ ] No linting errors (checked with <code>flake8</code> or <code>pylint</code>)</li>
</ul>
<h4>Testing</h4>
<ul>
<li>[ ] Unit tests written for new functions/classes (where applicable)</li>
<li>[ ] All existing tests still pass</li>
<li>[ ] Manual testing completed and documented</li>
<li>[ ] Edge cases considered and tested</li>
<li>[ ] Tests are documented with clear descriptions</li>
</ul>
<h4>Code Review</h4>
<ul>
<li>[ ] Pull request created with clear description
<ul>
<li>What changed</li>
<li>Why it changed</li>
<li>How to test it</li>
</ul>
</li>
<li>[ ] At least 1 team member has reviewed and approved</li>
<li>[ ] All review comments addressed or discussed</li>
<li>[ ] No unresolved conversations in PR</li>
</ul>
<h4>Documentation</h4>
<ul>
<li>[ ] Docstrings added to all functions and classes
<ul>
<li>Purpose of function</li>
<li>Parameters described</li>
<li>Return values described</li>
<li>Example usage (if complex)</li>
</ul>
</li>
<li>[ ] README updated if feature affects user experience</li>
<li>[ ] GitHub issue updated with outcome/notes</li>
<li>[ ] Any new dependencies added to <code>requirements.txt</code></li>
</ul>
<h4>Integration</h4>
<ul>
<li>[ ] Code merged to <code>main</code> branch</li>
<li>[ ] No merge conflicts</li>
<li>[ ] Application runs successfully after merge</li>
<li>[ ] No breaking changes to existing features</li>
<li>[ ] Database migrations run (if applicable)</li>
</ul>
<h4>Demo-Ready</h4>
<ul>
<li>[ ] Feature works end-to-end</li>
<li>[ ] Can be demonstrated to stakeholders</li>
<li>[ ] User-facing features have been tested in browser/interface (when applicable)</li>
<li>[ ] Performance is acceptable (no significant slowdowns)</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> DoD standards agreed upon</p>
<p><strong>TASK:</strong> Publish DoD in GitHub under Team Working Agreement</p>
</blockquote>
<hr>
<h3>3.2 GitHub Workflow</h3>
<ul>
<li>At least 1 approval required</li>
<li>Branch naming convention (feature/)</li>
<li>No direct commits to main</li>
<li>PR Process
<ul>
<li>Link to GitHub issue</li>
<li>Fill out PR template</li>
<li>Request specific reviewer</li>
</ul>
</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> GitHub standards agreed upon</p>
<p><strong>TASK:</strong> Publish Workflow in GitHub under Team Working Agreement</p>
</blockquote>
<hr>
<h3>3.3 Communication Protocols (5 min)</h3>
<p><strong>WhatsApp channels setup</strong></p>
<ul>
<li>#team-general</li>
<li>#announcements</li>
<li>#daily-scrum
<ul>
<li>Tri-weekly starting Wednesday</li>
<li>Follow specific format</li>
</ul>
</li>
</ul>
<p><strong>Meeting schedule for Sprint 0:</strong></p>
<ul>
<li>Sprint Review: [Date Week 3]</li>
<li>Retrospective: [Date Week 3]</li>
<li>Next Sprint Planning: Monday, March 2, 1200 - 1400</li>
</ul>
<blockquote>
<p><strong>OUTPUT:</strong> GitHub standards agreed upon</p>
<p><strong>TASK:</strong> Publish Communication Protocol in GitHub under Team Working Agreement</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>