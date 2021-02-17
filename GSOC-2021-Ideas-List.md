## Starter ideas for GSOC 2021

This page provides a set of ideas for [GSOC](https://summerofcode.withgoogle.com) student projects.  Students: these are just suggestions to get the process started, we greatly prefer that you propose your own unique ideas.  Because Graphcat is an explicitly domain-agnostic toolkit, you should have no trouble finding a way to incorporate it into your current interests or research.  Bottom line: you be you.

For details on participating in GSOC, see the [Student Guide](https://google.github.io/gsocguides/student), particularly the section on [Writing a Proposal](https://google.github.io/gsocguides/student/writing-a-proposal).  We recommend that you take a look at the [Graphcat documentation](https://graphcat.readthedocs.io) and run through our [Tutorial](https://graphcat.readthedocs.io/en/stable/tutorial.html) and the [User Guide](https://graphcat.readthedocs.io/en/stable/user-guide.html) to get a good feel for how Graphcat works.  Contact us via [Chat](https://graphcat.zulipchat.com) at any time for questions and feedback on your ideas.  And make sure you keep your eye on the [Timeline](https://summerofcode.withgoogle.com/how-it-works/#timeline)!

### Idea 1 - Integrate Graphcat with a domain of your choosing

Description: this is the job that Graphcat is designed for.  In this scenario, you pick a domain that’s of interest to you (text processing, machine learning, signal processing, physics solvers, autonomous robots, **whatever**), and decompose that domain into a set of data structures and tasks that can be used with Graphcat.  Ideally, you want to create a set of tasks that can be flexibly combined using Graphcat’s computational graphs to solve lots of different problems for end-users.

Prerequisites: you’ll need to know Python, Graphcat, and your chosen domain well enough to decompose it into a set of Graphcat-compatible data structures and tasks.

Deliverables: you’ll need to publicly host your work so that we can link to it as an example of how to use Graphcat.  You’ll also need to writeup a tutorial on how your integration works, which we will incorporate into the Graphcat documentation and website.

Difficulty: low, because your focus will be on your chosen domain, and your code won’t require peer review or integration into our testing.

Mentors: Tim, Andy, Gabe.

### Idea 2 - Integrate Graphcat with *multiple* domains of your choosing

Description: This takes Idea 1 and dials it up to eleven.  In this scenario, you pick more than one domain that’s of interest to you and decompose them into a set of data structures and tasks that can be used with Graphcat.  Want to combine cartographic data with audio to train machine learning algorithms?  This is the idea for you.  As with Idea 1, you’ll have to create sets of tasks that can be combined in flexible ways.  

Prerequisites: you’ll need to know Python, Graphcat, and your chosen domains well enough to decompose them into a set of Graphcat-compatible data structures and tasks.  Because you’ll be taking on multiple domains at once, you’ll have to scale back on the number of features you implement for each, and you’ll have to have plausible ways to use the combined data.

Deliverables: you’ll need to publicly host your work so that we can link to it as an example of how to use Graphcat.  You’ll also need to writeup a tutorial on how your integration works, which we will incorporate into the Graphcat documentation and website.

Difficulty: medium, because your focus will be split across multiple domains, but your code won’t require peer review or integration into our testing.

Mentors: Tim, Andy, Gabe.

#### Idea 3 - Use Graphcat to implement a parallel workflow in the domain of your choosing

Description: In this scenario, you will develop examples of how Graphcat streaming computational graphs can be run in parallel.  You’ll have to choose a problem where parallel processing makes sense, and develop Graphcat-compatible data structures, extents, and streaming-compatible tasks to solve that problem.

Prerequisites: you’ll need to know Python, Graphcat, and your chosen domain.  You’re going to want to have a reasonable understanding of parallel processing, and familiarity with one or more ways to implement parallelism, such as threading, multiprocessing, MPI, or something more exotic.

Deliverables: you’ll need to publicly host your work so that we can link to it as an example of how to use Graphcat.  You’ll also need to writeup a tutorial on how your integration works, which we will incorporate into the Graphcat documentation and website.

Difficulty: medium, because parallel processing is hard, but your code won’t require peer review or integration into our testing.

Mentors: Tim, Andy.

#### Idea 4 - Take a Graphcat subsystem like visualization or logging and expand it

Description: As a relatively new project, some of Graphcat’s functionality is a little thin.  This is your opportunity to make contributions directly to the codebase.  Debugging computational graphs can be somewhat tricky, which is why logging and visualization are two areas where we’re open to proposals, but any area where you think functionality could be expanded is fair game.

Prerequisites: you’ll need to have excellent Python skills, demonstrate that you understand Graphcat at a deep level, and show that you can design an API that others will want to use.  You’ll need to know how to use git, branches, and gitlab.com to submit pull requests.

Deliverables: fully documented code, regression tests, and an entry in our user guide.

Difficulty: hard, because we are sticklers when it comes to good API design, and we are uncompromising about maintaining 100% code coverage and excellent documentation.

Mentors: Tim.

#### Idea 5 - Design and implement a new computational graph type

Description: You’re choosing this scenario because you already know computational graphs like the back of your hand, and the static, dynamic, and streaming graphs we already provide just aren’t enough.  You’ll be contributing code to the heart of Graphcat, in the form of a new implementation of the `Graph` interface.

Prerequisites: you’ll need to have excellent Python skills, demonstrate that you understand Graphcat at a deep level, have a concrete proposal for a new graph type, and show that you can design an API that others will want to use.    You’ll need to know how to use git, branches, and gitlab.com to submit pull requests.

Deliverables: fully documented code, regression tests, and an entry in our user guide.

Difficulty: hard, because we are sticklers when it comes to good API design, and we are uncompromising about maintaining 100% code coverage and excellent documentation.

Mentors: Tim.
