# Project management for developers who hate project management

Danger! Opinions ahead!

For someone who doesn't consider themselves a project manager, I've
ended up managing more than a few projects over my career in software
development - from web apps to data pipelines to machine learning
solutions; from consulting to enterprise. These experiences have led
me to a number of opinions on project management, which have also been
informed by the books I've read and the mentors I've had. I'm writing
down these opinions here in the hope that they might be of benefit to
someone else too.

Because I'm a developer first, the philosophy I present is primarily
based around minimising project management effort, meaning that I want
any process/activity/overhead I adopt to be high bang-for-buck. That's
not to say other activities aren't valuable at all, it's just that I
haven't (yet) found or considered them to be valuable enough to
justify taking time away from dev work.

I've also come to appreciate just how different the management needs
are for different organisations, teams, and kinds of software. The
unique combination of projects I've managed have definitely influenced
these opinions, so you will likely find your own projects may not be
best served by all of the ideas presented here. If anything, I hope
these writings open your eyes to some approaches or perspectives you
hadn't considered before. I also hope they also encourage you to think
deeply about what works best for your team rather than simply
following someone else's process verbatim.

Finally, this is not a comprehensive guide - it's more of a
semi-structured brain dump of thoughts I have on a range of project
management related topics.


## Process

* i.e. the workflow your team follows to deliver work, including:
  * Requirements, design, and documentation practices
  * Regular team meetings
  * DevOps/MLOps: Git, experimentation, testing, and deployment
  * Validation that a solution has
    [delivered value](https://youtu.be/DYvhC_RdIwQ)
* Do NOT blindly adopt someone else's process in its entirety
  * "Agile with a capital A" sold to your company will likely be full
    of unnecessary processes that aren't relevant to your team.
  * See: [Agile is Dead](https://youtu.be/a-BOSpxYJ9M).
* The less process you have the better - only have processes that
  serve you and your team well.
  * Start with a minimal set of team processes (e.g. meetings,
    documents, sign-offs, deployment procedures), and only add/change
    a process to address a specific issue.
  * Document the issue + reasoning so that the process can be reviewed
    and potentially removed in future if it (so that no one can cry
    [Chesterton's Fence](https://en.wikipedia.org/wiki/G._K._Chesterton#Chesterton's_Fence))
  * Regularly review your team processes - if something isn't adding
    value, throw it out.
  * Changes to process should be agreed to collectively by the team,
    with confirmation by the project manager.
* I have a similar philosophy for Git workflows, where there is a
  trade-off between picking a workflow that is simple vs. one that
  addresses specific issues you will run into.
  * E.g. feature branches enable working on multiple features at once,
    version branches enable hotfixes on old versions.
  * Discussed more in [GitNoon Lesson 3](https://technoon.org/gitnoon/lesson_3/slides.html#/lunch-talk-collaboration-workflows).
* Standardisation of process can be good, but give project teams and
  individuals autonomy over how they deliver their work.
  * E.g. A web dev team can likely estimate project tasks fairly well
    up front, but a data science team will likely need to rely much
    more heavily on timeboxed investigations for (risky) tasks where
    the correct approach is not known up front.
  * E.g. Many developers spend their careers investing in skills for a
    specific operating system or text editor - don't force everyone to
    standardise unless you have a very good reason.
  * There is a trade-off to make for any possible standard between the
    benefits of standardisation and the benefits of autonomy.
  * A good compromise can be to have "sane defaults" that all teams
    should follow unless they have a good reason not to - avoiding a
    large number of arbitrary differences while still allowing teams
    to do their own thing where it makes sense.


## Regular Meetings

* A few regular meetings will likely be valuable, but the fewer the
  better
  * There's nothing wrong with scheduling an ad-hoc meeting if you
    really need one later.
  * If you're sitting in a meeting that feels like people are having
    to come up with stuff to fill in the time, you probably don't need
    that meeting.
* (Sprint) Planning Meetings
  * You'll want an initial project planning meeting to estimate the
    initial project tasks and then a regular planning meeting to
    estimate tasks that have been added along the way (see the section
    on Estimation below).
  * If you're working in sprints, have a planning meeting before each
    sprint and allocate tasks to be completed in the upcoming sprint
    * Depending on how interchangeable skills on the team are, you may
      or may not want to allocate tasks to specific team members
    * Set a sprint duration that works for the team and project, and
      change it as needed.
      * I often find starting with a 1 week cadence is a good way to
        iterate quickly and check-in that processes are working, then
        switching to 2 weeks if the team and work stabilises.
    * When allocating work for a sprint, don't forget to account for
      general overheads (company meetings, breaks, etc.) and BAU
      (business as usual) tasks (especially important if your team is
      responsible for system maintenance, as maintenance tasks are
      unpredictable).
* Standups (typically daily)
  * Useful to keep a finger on the pulse of how everyone's going with
    their work and to spot issues before they result in a delay.
  * Each team member reports:
    * What they did yesterday
    * What they're doing today
    * Anything blocking them
    * Any new information the team needs to know
  * **KEEP THEM SHORT!**
    * Use a 1-2 min stopwatch per person if needed.
    * Someone needs to be responsible for calling out conversations
      that should be taken offline (anything that goes beyond the
      points above).
  * Have them as often as needed for the team and project - e.g. if
    your team is working across multiple projects, there might not be
    much to say at a daily standup.
* (Sprint) Retrospectives
  * A time to reflect on team processes and the project in general to
    identify issues and make changes
  * You probably don't need these - I've found teams often don't have
    that much feedback to provide on such a regular basis, or don't
    feel comfortable sharing feedback in an open forum.
  * You're probably better off having short one-on-one check-ins
    (particularly with juniors) to prompt introspection into where
    they see inefficiencies, issues, annoyances. Ad-hoc meetings can
    be used to propose changes to address these issues.
  * Document change decisions (with reasons) and assign action items
    to **individuals** (otherwise the [bystander effect](https://en.wikipedia.org/wiki/Bystander_effect) means
    nothing will get done).
  * A formal retrospective at the end of a project might still be a
    good opportunity to reflect collectively as a team on lessons
    learned (feedback for discussion might be best collected
    anonymously beforehand).
    * When collecting feedback, try guiding thinking with a grid of:
      Start Doing, Stop Doing, Do More, Do Less.
* (Sprint) Showcase
  * If you have stakeholders beyond the project team, then getting
    feedback on your work from them regularly is crucial (you might be
    surprised with what they have to say, and you want surprises
    earlier rather than later).
  * Might be best to set as an ad-hoc meeting that you only organise
    when you have something to show.
* Meetings in general
  * Every meeting needs a clear purpose like the ones above.
    * Send an agenda, including the intended outcome/action for the
      meeting.
  * If you don't come away with action items, what was the point of
    the meeting?
  * Avoid cancelling meetings at the last minute, and don't let it
    become a habit.
  * Make meetings the right length
    * If you need to make a quick decision from 2-3 people, just book
      5-15 mins - no one said the minimum meeting booking has to be 30
      minutes.
    * If you need an in-depth discussion with stakeholders, book an
      hour or even 2 hours.
      * It might be hard to get a longer block of time from
        stakeholders, but it's better than having a half hour meeting
        that barely gets past the context and then having to book
        another half hour the following week where you have to cover
        the same context again.
  * Keep meeting invite lists small
    * Only invite people who need to be there to contribute to a
      decision or are the ones who will be implementing the decision.
  * Preparing pre-reading material for complex discussions is
    worthwhile.
    * It could save a lot of time if everyone read it in their own
      time before the meeting (though no one ever does).
    * It is *still* useful to organise your thoughts for how you will
      provide the context to bring everyone up to speed during the
      meeting.


## Requirements

* Begin every project by gathering requirements.
* Start by getting a *comprehensive* list of the stakeholders for the
  project, including:
  * Who's going to use it
  * Who's rolling it out (e.g. change managers)
  * Who's paying for it (e.g. client, exec sponsor)
    * Always be actively aware that the objectives of the users and
      the paying party may not be the same.
  * Who can block it (e.g. security, legal)
* Ideally, you'll want an actual user embedded within the project team
  to be constantly providing input to design and development
  decisions - not just answering questions at a planning meeting once
  a week.
  * If nothing else, getting an actual user in the team is a sign that
    they're invested enough in the project that they (or their
    business unit) is willing to dedicate time to it (if they're not
    willing to give up their own time, how do you know they're not
    just wasting yours?).
* "There's no such thing as IT solutions, only IT problems"
  * Don't make a technology choice the foundation of your project
    * "We are going to help insurance assessors make more financially
      prudent decisions with less effort" as the seed for a project is
      more directly tied to business value and more open to a range of
      solutions than "we are going to build an AI insurance claim
      assessment tool".
  * Every solution is really a process change for the user, where that
    process change is supported by technology.
  * One good way to discuss the requirements for a solution is to
    completely forget about technology initially and just discuss what
    a user needs to be able to do/achieve.
    * This is particularly powerful for avoiding magical thinking
      around technologies like AI: Start by describing how the desired
      process would work without any AI (or even computers at all),
      allowing for an infinite amount of human effort if needed - then
      start thinking about where AI (or other tech) would be a good
      fit for implementing part of the process.
* Requirements gathering isn't a purely non-technical exercise
  * It's very helpful for the architect of the solution to engage in
    requirements gathering.
  * While discussing requirements, ideas can begin forming about the
    shape of possible solutions, often leading to questions that are
    important for shaping the solution.
  * Important to be able to push back against requirements that are
    impossible to implement or go against the grain of available
    technologies.
* How to capture requirements:
  * Asking stakeholders for requirements directly almost never works.
  * Have a broad discussion about what they're trying to achieve, then
    present them with possible solutions, and have them raise
    objections to those solutions.
  * Ensure all requirements are tied back to business value
    * Running an [Impact Mapping](https://www.impactmapping.org/)
      workshop can be a good way to develop a set of requirements tied
      to value.
  * Consider how you're going to evaluate whether value is being
    delivered (ideally, right from the early stages of the project).
* What requirements to capture
  * Include both functional (*what the software does, verbs*) and
    non-functional (*how it does it, adverbs*) requirements.
  * Include an explicit list of in-scope and out-of-scope items
    * The last out-of-scope item should always be "anything not
      explicitly listed as in-scope" ;)
  * Initial assumptions.
  * Agreed metrics for measuring sucess.
    * Particularly important for predictive modelling problems in data
      science.
* Document requirements, and get them signed-off by stakeholders
  * For a client, this will likely be the foundation for a
    statement-of-work. For an internal project, this will likely be
    the foundation for a business case.
  * The requirements will almost always change over the course of the
    project, but having initial requirements signed-off is important
    to be able to highlight where those changes have occurred when
    they start costing more time.


## Design

* Based on your requirements, you can start designing.
* While the prototyping/[plan to throw one away](https://wiki.c2.com/?PlanToThrowOneAway) philosophy
  is useful, I generally feel modern software development has
  abandoned up-front design to an unhealthy degree.
* Upfront design is an important step to:
  * Better understand your requirements (and identify more questions
    for stakeholders)
  * Spot as many risks and issues sooner rather than later
* Remember: the design artifact isn't the primary goal, the process of
  thinking through the problem is.
  * As the old saying goes: "plans are useless, but planning is
    indispensible"
  * When the requirements (almost inevitably) change and require
    design changes, you'll have a good understanding of the
    alternatives.
* For a simple project, a simple diagram of boxes and lines for the
  major components might be enough.
* You probably want at least a basic mockup for any UI.
  * Get this approved by relevant stakeholders, as its probably the
    most tangible part of the design for them to give feedback on and
    correct any incorrect assumptions.
* For more complex projects, consider adopting (or using parts of)
  the [4+1 architectural view model](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model):
  * Begin with documentation of your requirements.
  * Construct "views" that describe the system's design from different
    perspectives.
    * The point of your views is to communicate how the design will
      meet the documented requirements.
    * Only include views that are particularly relevant to the project
      at hand, e.g.
      * A box+line diagram for a *logical view* is almost always
        useful to communicate the overall shape of the design.
      * A flowchart or sequence diagram for a *process view* is useful
        for non-trivial pipelines or sequences of events between
        components.
      * A UML class diagram or a folder structure for a *development
        view* could be useful if splitting up dev work will be
        non-trivial.
      * Other views like a database ERD might be useful for certain
        kinds of projects.
    * Include an inventory of components in each view (see below) to
      provide additional detail that cannot be communicated visually.
  * Describe scenarios (the "+ 1") of how the system will operate in
    key use cases (e.g. standard operation, important edge cases).
    * Again, the goal is to demonstrate how the design will meet
      requirements.
  * Describe considered alternative designs of the whole system or
    particular components, what merits they have, and why you didn't
    choose them.
    * These may be useful when considering alternatives in the face of
      changing requirements later.
* Software architectural patterns and design patterns can be useful to
  leverage in your design as each has well understood trade-offs in
  terms of common requirements, helping you to consider which will be
  a good fit for your project's requirements.
* Diagramming tips:
  * Always define what colours, line types, shapes actually mean.
  * A useful way to structure a design document around a diagram is to
    write an **Inventory** with a section for each component to
    describe it and provide any details relevant to it and it's
    relationships to other components.
  * [Mermaid](https://mermaid.js.org/) diagrams are a great way to
    make diagrams version-controllable and AI editable, and to avoid
    the temptation to obsess over the exact layout.


## Estimation

* Based on your design, you can start estimating how much effort it
  will take to deliver.
* NEVER provide an estimate for anything on the spot in front of a
  client/stakeholder - ALWAYS say you'll get back to them.
* Remember that underestimation is MUCH more common than
  overestimation:
  * Developers are builders - they naturally have an optimistic
    mindset about building things.
  * Underestimation error is bounded (a task can't take negative time)
    while overestimation is unbounded (a task could take infinite
    time - i.e. be impossible).
* Create a backlog of tasks necessary to implement the design.
  * Each task should have clear acceptance criteria and capture any
    known details about how it should be implemented.
* Run [Planning Poker](https://en.wikipedia.org/wiki/Planning_poker)
  with the entire dev team to estimate each task in the backlog:
  1. Each backlog task is discussed by the team until everyone feels
     comfortable in their understanding of its requirements.
  2. Every team member secretly picks a card with their estimate
     * Secrecy avoids the [anchoring effect](https://en.wikipedia.org/wiki/Anchoring_effect).
       * For more on how to get good estimates from people, see this
         chapter on [Judgemental Forecasts](https://otexts.com/fpp3/judgmental.html).
     * A Fibonacci sequence of numbers on cards is often used to avoid
       underestimation of larger tasks.
  3. If the team agrees (or is pretty close), then you have the
     estimate for that task.
     * For small differences, taking the higher number helps avoid
       underestimation.
  4. If there is disagreement, further discussion is necessary to
     understand why - have requirements been misunderstood? Are there
     risks that only some thought about?
  5. After re-discussing - go back to step 2.
  6. If a task is estimated as longer than 5 days, it should be split
     into smaller tasks.
* Planning Poker estimates won't be perfect, but:
  * They're probably better than any one team member's estimates.
  * They build a strong collective understanding of the requirements
    and design across the whole team right from the start of the
    project.
  * They encourage **every** team member to actively consider the work
    to estimate long they think a task will take, rather than
    passively sitting back and letting others estimate.
* Planning Poker may take a while (especially for teams new to it),
  but I have found it's always worth the time.
  * Take regular breaks (you can even have a special card to call for
    a break), run it over multiple sessions if needed.
* I prefer to estimate in days of effort, because:
  * It is more concrete to think about than arbitrary "points"
    * When you start observing your progress (see the next section),
      you'll start to learn how long an "estimated day" of work
      actually takes on average.
  * Using days instead of hours steers away from underestimation.
    * It's never "just a five minute change" once you've added in time
      for setting up a branch/pull-request, updating your dev
      environment, code review, testing, deployment, etc.
* Running Planning Poker:
  * Get yourself a set or three of nice physical cards!
    E.g. [From Mountain Goat Software](https://merch.mountaingoatsoftware.com/products/planning-poker-cards)
  * For remote teams, there are a LOT of free online tools, but watch
    out for limits before they start charging. [This one seems fine](https://scrumpoker-online.de/).
* Estimation during the project:
  * Requirements change, tasks weren't thought of up front, etc.
  * When this happens, add new tasks and estimate them with planning
    poker at your regular team planning meeting (avoid modify existing
    estimated tasks; cancel them if they're no longer relevant).
* But what if it's impossible to estimate a given task...
  * Some projects have lots of tasks that are almost impossible to
    estimate up front - e.g. data science projects where you don't
    know how many different models you'll need to try to get something
    accurate enough, or what unexpected modelling challenges might
    arise.
  * Firstly, if you're in such a project, you and your stakeholders
    need to appreciate that timely delivery of fixed requirements to a
    fixed deadline is almost impossible.
    * It falls into the category of "research-oriented development"
      that has been [identified as a key schedule risk](https://www.oreilly.com/library/view/rapid-development-taming/9780735634725/).
  * Using timeboxed investigations is probably your best bet for
    managing such unknown tasks:
    * Agree on an amount of time (i.e. effort) that should be put into
      a task to learn as much as possible as quickly as possible.
    * Reconvene after that time has elapsed to re-evaluate - is enough
      understood to estimate the remaining work? Is another timebox
      required?


## Observability

* Once you've kicked off the project, one of the most important
  ongoing project management tasks is to monitor progress.
* Doing this wrong can be very time-consuming, so keep it simple.
* Use a simple Kanban board to track your backlog of tasks (along with
  their descriptions and estimates).
  * Something simple like [Trello](https://trello.com/),
    [Wekan](https://github.com/wekan/wekan), or
    [Taiga](https://taiga.io/) will do.
    * More complex tools like Jira can work if you are forced to use
      them, but you'll need to ignore all the visual noise and just
      focus on the features you need.
  * Minimise the number of lanes - start with "backlog", "in
    progress", "blocked", and "done". You might also find these useful
    in certain situations:
    * A "sprint backlog" of tasks allocated to this sprint.
      * If you don't finish all the tasks allocated to this sprint -
        who cares, just move them to the next sprint.
    * "Code review" or "testing" if these processes require a
      non-trivial amount of time from someone other than the person
      assigned to the task.
    * "Ready for deployment" if your software requires deployment.
  * As project manager, you should review and take action on the
    "blocked" list regularly.
  * Capture discussions about each task in its comments rather than in
    messages/emails.
  * As project manager, you're probably going to need to remind team
    members to update the status of tasks - one way is to have the
    Kanban board up during standups (which helps with discussing what
    has been done and what will come next) and drag tasks around as
    needed.
* You only need one visualisation: A simple [burn-up chart](https://www.atlassian.com/agile/project-management/burn-up-chart)
  ![Image of a burn-up chart](https://raw.githubusercontent.com/ben-denham/stay-on-target/main/screenshots/burnup.png)
  * A burn up chart tracks two lines against time:
    1. The "estimated days" of work completed so far
       * The slope of this line is your *velocity*, or how long it
         really takes for your team to complete "1 estimated day" of
         work on average.
       * A task has to be completed in its entirety before it counts.
         * If your tasks are too big for this to clearly communicate
           progress, split them into smaller tasks. Don't fool
           yourself with an optimistic "this is 90% done" when it's
           really going to take 2 more weeks.
    2. The total "estimated days" for all project tasks.
       * In a perfect world, this line would remain flat,
         [but this is not a perfect world](https://youtu.be/Kl3H4vMqYNo).
       * It will go up over time as new tasks are added to the project.
  * A burn up chart clearly communicates the key things you need to
    know about project progress (to both you and the stakeholders you
    need to communicate these issues to):
    * Projecting the two lines forward until they meet gives you the
      estimated completion date for the project - derived directly
      from the data without wishful thinking!
    * If the "total" line is increasing steeper than the "completed"
      line, then the project will never finish until you reign in
      requirements!
    * You'll also be able to see if your velocity is speeding up or
      slowing down.
  * Implementations:
    * [Screenful](https://screenful.com/) has a great burn-up chart
      that runs on top of many task tracking tools.
    * I've also built a simple burn-up chart on top of Jira's APIs that
      [looks like a targeting computer](https://github.com/ben-denham/stay-on-target).


## Risks

* Managing risk is arguably the primary concern of project management.
* Always be on the lookout for risks that could:
  * Invalidate the whole project.
  * Put the project off-schedule or over-budget.
  * Require major changes in the approach to the project.
* For bigger projects or if there are a lot of risks, consider setting
  up a risk register to capture:
  * The likelihood and impact of the risk (which give you a "risk
    rating")
  * What you have decided to do about the risk
  * (the risk register should be reviewed regularly with stakeholders)
* Do everything you can to address risks as soon as possible.
  * In particular, for risks that could invalidate the whole project
    this is the "fail fast" mentality.
  * When planning work, prioritise tasks that will confirm or mitigate
    risks.
    * Especially important if they could impact other elements of the
      design.


## Software Maintenance

* Maintaining a long-lived piece of software is a **war against
  entropy**.
* As a sand-castle naturally erodes over time, so a piece of software
  naturally becomes legacy code that no one understands.
  * "Legacy code" isn't only old code, it's **any code that no one no
    longer understands**.
    * It could be a project you made just last month and can't
      remember anything about.
    * AI-generated code is immediately legacy code until someone
      attempts to understand it.
  * Also remember that legacy code isn't bad code - the fact that you
    still care about maintaining it means it must be useful!
* How does entropy happen?
  * Before you write software, you have a *specification* (be it
    formal requirements, or an idea in your mind).
  * Turning that specification into code requires making
    *implementation decisions*.
  * If specifications and decisions are not remembered or well
    documented, and the code is the **only** reference, then a
    maintainer can't tell the difference between specification and
    implementation detail.
    * The difference might be obvious to the original implementer
      because their code "fits their brain", but it almost certainly
      isn't to another maintainer.
  * When that happens, implementation details effectively become part
    of the specification, greatly increasing the complexity of the
    effective specification that must be upheld while making changes.
    * This can also happen when users begin relying on implementation
      details.
  * Users also expect software to change over time, adding more to the
    specification.
    * Often in ways that will be at odds with original implementation
      decisions.
    * Often without any review to remove features that are no longer
      needed from the specification.
* If you lose the war against entropy:
  * No one feels confident to make changes to the software without
    breaking it.
  * Changes become slow, expensive, and risky.
  * In some cases (especially when verification of correctness isn't
    simple, e.g. data pipelines), users no longer trust the software.
* How do you fight the are war against entropy?
  * Documentation (see the next section).
    * If you're in documentation debt - take action! E.g. Have the
      entire team devote the first half-hour of every day to
      documentation (while they're fresh and undistracted by other
      work).
  * A regression test suite that acts as living (i.e. executable)
    documentation of the specification/intent.


## Documentation

* What to document?
  * Requirements
    * If you haven't documented your requirements, how does the team
      know what you're trying to deliver?
    * Also important for understanding the original intent for a piece
      of software when planning changes in the future.
  * Design/architecture
    * How much you need will vary with the complexity of the project,
      see the section above on Design.
  * Any idea/decision/insight that occurs along the way
    * The knowledge gained by a team about a domain/project is
      probably more valuable than the software they deliver
      (especially in fields like data analysis, where a chart is
      useless if no one understands and trusts the data-processing
      decisions that sit behind it).
  * Code comments
    * DO NOT explain *how* the code works (good code should be
      readable enough to do this for itself).
    * DO explain *why* the code is needed and why you've don it this
      way (so that a decision could be made to change/remove it
      later).
  * Team processes
    * A new team member should be able to get themselves set up with
      minimal hand-holding from a current team member.
* Reduce friction to documentation
  * If documentation is a pleasant experience, people are more likely
    to do it.
  * Have easy-to-remember rules for where docs should live, and use
    (short!) checklists of what to document to prompt the right
    thinking.
* Foster a culture of documentation.
  * Make sure important conversations in messages/emails get
    documented somewhere more permanent.
  * If someone asks a question, reply with a link to where the answer
    lives (if there is no doc to link to, make it!).
  * The docs are everyone's responsibility - if you see something's
    wrong, fix it! If you're not 100% sure it's wrong, at least add a
    comment saying that you think it's wrong and what you think the
    right answer is.
* Docs about the code should live with the code.
  * Keep them in the same repo so that they can be version controlled
    together.
  * Any pull-request to change the code should not be approved unless
    the docs are also changed at the same time.
* Document in plain text.
  * [Markdown](https://www.markdownguide.org/) FTW!
  * Don't lock your knowledge within a proprietary system/format.
  * Plain text can be migrated more easily between systems.
  * So many tools can search/analyse/summarise/work-with plain text:
    text editors, git, grep and (especially now) GenAI.
  * Want a nice browser and/or editor for your Markdown? Consider
    something like [Obsidian](https://obsidian.md/).
  * See "The Power of Plain Text" in *The Pragmatic Programmer*.
* Using GenAI to generate docs is often a bad idea.
  * If it's generated from the code, then it tells you nothing more
    than what the code already said. If anyone wants a summary of the
    code, they can always ask AI themselves later.
  * Any bullet points of knowledge you need to feed an AI will likely
    be better than anything the AI generates based on them.
    * Verbose AI output will be a hindrance to human consumption and
      maintenance of docs later on.
  * Some use cases could still be valid.
    * E.g. extracting a requirements list from a meeting transcript
      (where you can verify that the list actually captures the points
      you heard during the meeting).


## Context Switching

* If you find yourself working on multiple projects at once, context
  switching can become a real productivity killer.
* Inspired by [Time Management for Teachers](https://youtu.be/SuhGwaZiNIk),
  I use a simple document to manage context across projects.
* The document looks something like this:
 ```
# TODO

* Send a requirements meeting invite for project 1
* Work on feature X for project 2

# Projects

## Project 1

* Need to review prototype provided by client
* Need to consider performance implications for client-server vs peer-to-peer architecture

## Project 2

* We've decided to use a peer-to-peer solution because...
* Still waiting to hear back from client about requirement X
 ```
* The `TODO` section is a list of things that need your attention next
  (across any project).
  * If something is a priority that needs your attention soon, add it
    to the TODO list.
  * When you come out of a meeting, get straight back into work by
    picking the first item from your TODO list.
* Each project's section becomes a place to keep track of the current
  context for that project:
  * Including: Things you're waiting on and might need to follow-up
    on, random thoughts, decisions/ideas you need to document but just
    want to get out of your head quickly
  * Before switching away from a project, dump anything in your mind
    into that project's section.
  * When you come back to a project, read the list to easily reload
    the context.
  * You can periodically review the notes for all projects to identify
    new items for the `TODO` list (e.g. following up with someone for
    something they promised to send through).
* Stop struggling to remember a million things at once, just chuck
  them in this document and feel free to forget them with the
  confidence that they are safely stored.
  * To steal a quote: **Declare bankruptcy on your memory**.
* Don't overcomplicate this with a fancy notes system - a plain text
  file is low friction/effort for me to edit so it encourages me to
  dump into it early and often.
* Ideally, use a text editor that lets you collapse/expand each
  section under a heading so that you can avoid being overwhelmed by
  information.
  * Keep only the `TODO` section expanded by default.
  * Only open a project's section when you need to review it.


## Recommended Reading

While I can't remember exact sources to cite, a lot of the ideas above
have been heavily influenced or taken from the following books:

* [The Pragmatic Programmer](https://en.wikipedia.org/wiki/The_Pragmatic_Programmer) -
  an absolute classic covering the whole craft of software development
  that I recommended even to non-developers. The authors would go on
  to be two of the original signatories of
  [The Manifesto for Agile Software Development](https://agilemanifesto.org/).
  A must read for intermediate developers and above - but I suspect
  the wisdom may be lost on juniors who have not yet experienced the
  pain that it teaches you to avoid.
* [The Mythical Man Month](https://en.wikipedia.org/wiki/The_Mythical_Man-Month) -
  another classic written in the 70s mostly about a development
  project in the 60s, and I'm honestly impressed by how relevant the
  ideas remain half a century later. Reading the 20th Anniversary
  Edition is especially recommended to see Brooks' reflections on how
  his ideas and predictions aged into the 90s.
* [Engineering Software as a Service](https://saasbook.info/) - this
  book and it's accompanying online course are a fantastic
  introduction to all aspects involved in the end-to-end delivery of
  software.
