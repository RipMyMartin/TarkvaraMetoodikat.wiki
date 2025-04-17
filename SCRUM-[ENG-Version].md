# SCRUM

## Theoretical Part

### 2. Scrum

![Scrum Image](https://github.com/user-attachments/assets/05ce7c23-cb2c-4bfe-9e0b-def133863a97)

**What is Scrum?**

Scrum is a flexible project management methodology that helps teams structure and manage their work through values, principles, and practices. Like a rugby team, from which the name is derived, Scrum encourages teams to learn from experiences, organize their work independently, and continuously improve to achieve better results.

While Scrum is most commonly used in software development, its principles can be applied in any team-based work. The popularity of Scrum comes from its flexibility – it helps organize work through clear meetings, tools, and roles, all aimed at making the process smoother and more efficient.

### Key Components of Scrum

1. **Sprint**
   
   A Sprint is a time-boxed period (usually 1–4 weeks) during which the Scrum team focuses on a specific set of work items to complete. Each Sprint ends with a review and retrospective, allowing the team to learn from their experience and adjust their approach if necessary.

   **Sprint Planning:**
   - Starts with defining the backlog and prioritizing tasks.
   - Every Sprint must have a clear goal, such as developing a product feature or adding new functionality.
   
   **Working Process:**
   - New tasks cannot be added during an active Sprint, except in exceptional cases.
   - Daily stand-up meetings help track progress and keep the team focused on tasks.

2. **Scrum Roles**
   - **Product Owner:** Responsible for the product vision and requirements, manages the backlog, and sets priorities for tasks.
   - **Scrum Master:** Helps the team follow the Scrum process, removes impediments, and ensures adherence to Scrum principles.
   - **Development Team:** Executes tasks and ensures goals are met in each Sprint. The team is autonomous and consists of specialists who support one another.

3. **Scrum Artifacts:**
   - **Product Backlog:** A list of all tasks and requirements managed by the Product Owner. This is a list of all the items the team will work on.
   - **Sprint Backlog:** Tasks selected for each Sprint.
   - **Increment:** The part of the product that is finished at the end of the Sprint and is ready for use, meeting the defined “Done” criteria.

![What is Scrum Process](https://github.com/user-attachments/assets/c99de1ae-ac0c-41ed-bb9a-d7115deafd96)

### Question:

Fill in the missing word: _____ is the central Scrum artifact that lists all ideas, work items, features, or tasks the team is working on. It is prioritized and actively worked on throughout the project lifecycle.

- Sprint Backlog
- Sprint
- Daily Scrum
- Product Backlog

### Introduction to Agile and Sprint

**What is a Sprint?**

- An iteration that can last anywhere from one week to several weeks.
- The Sprint organizes the workflow, sets the pace, and helps the team manage their time effectively.

**Determining Sprint Duration:**
- The Sprint duration is determined by the team based on their working style and comfort level.
- It’s important to find the right balance: a Sprint should not be too short to achieve valuable work, nor too long to maintain focus on goals.

### Sprint Results and Technical Debt Management

**Sprint Results:**
- At the end of the Sprint, the team analyzes the achieved goals.
- Individual tasks move back to the backlog and become technical debt in subsequent Sprints.

**Managing Technical Debt:**
- It is recommended to dedicate 10% of work time to eliminate technical debt.
- Regular retrospectives help analyze and improve workflows and teamwork.

**Why Do We Estimate Tasks?**
- Estimation simplifies Sprint and workday planning.
- Helps in distributing tasks and resources.

**Task Estimation Methods:**
- By time: estimating in hours.
- By complexity: estimating in person-hours.

### Question:

Which of the following statements about Scrum is correct?

- Scrum’s creators viewed their teams as a group working closely together to move the ball across the field.
- Multidisciplinary teams, with members from various fields, gather to create work items and deliver value to their users.
- Scrum is a Waterfall methodology.
- Scrum work is done in short cycles, called Sprints, and the team meets daily to discuss ongoing tasks and progress.

### Story Points

Tasks are estimated relative to each other. Therefore, it’s better to start with simpler tasks and then work on estimating more complex tasks. In teams where similar tasks are completed repeatedly during the project, documentation of typical task estimations can be gathered over time.

Task estimation is done by the whole or part of the team. The most effective estimation method is **Planning Poker**.

### What is Planning Poker?

- A collective task estimation method.
- Used in software development and suitable for all types of Scrum teams.

**How to Conduct Planning Poker:**
1. **Task List:** Create a list of tasks for estimation.
2. **Team Gathering:** Assemble a group of relevant team members and invite a facilitator.
3. **Using Cards:** Use cards for estimation.

**Planning Poker Cards:**
- Fibonacci numbers: 0, 1, 2, 3, 5, 8, 13, 20, 40, 100 (Story Points).

**Special Cards:**
- Question mark ("?") — Estimation uncertainty.
- Infinity symbol ("∞") — Task is too complex.
- Coffee cup (☕) — Time for a break.

### Scrum's Cyclic Meetings

1. **Sprint Planning:** The team defines what to do during the Sprint and sets goals.
2. **Daily Standup:** A brief 15-minute meeting where each member shares progress and obstacles.
3. **Sprint Review:** At the end of the Sprint, the work done is reviewed, presented to stakeholders, and feedback is collected.
4. **Sprint Retrospective:** The team discusses what went well and what can be improved to make future Sprints more efficient.

### Benefits of Scrum and Its Flexible Approach

- **Experimental learning and continuous improvement:** Scrum is based on the understanding that the team does not know everything at the beginning and evolves by learning from experiences.
- **Short cycles and flexibility:** At the end of each Sprint, the team can take a new direction, allowing them to adapt to changing conditions and demands.
- **Transparency and shared responsibility:** Clear roles and regular reviews create openness and accountability within the team, increasing work efficiency and quality.

### 2.3 Scrum and the VUCA World

Scrum supports working in a VUCA world by providing:

- **Clear roles and structured processes** that help the team stay focused even in a changing environment.
- **Continuous feedback** at the end of each Sprint, allowing the team to quickly adapt to changing conditions or requirements.
- **Iterative development** that helps reduce risks and solve complex tasks step-by-step.

## Project Structure

### Scrum Roles

1. **Product Owner:** Sets goals and decides what actions need to be taken to ensure "survival." Decides which resources to retain and sets priorities.
2. **Scrum Master:** Ensures the team follows the process and supports their focus.
3. **Development Team:** Writes code and completes tasks, ensuring all agreed-upon actions and strategies are executed.

## Summary

![Scrum Team](https://github.com/user-attachments/assets/62c592cc-1285-4548-84f4-ab05434c9c52)

## Practical Part

### Project Idea:

Create a consolidated application simulating “The Purge” scenario, where the user has to make decisions to survive for a certain period. The goal of the game is to survive by managing resources, avoiding threats, and making strategic decisions. This project allows iterative development, where new features are gradually added, and discussed at the end of each cycle.

### Iterations and Discussion Points

#### Sprint 1: Basic Structure and Initial Data

**1.1 Code Writing**
- **Goal:** Create the base structure where the player has certain resources (e.g., food supplies and energy level) and lifespan (game time) during which they must survive.

**1.2 Discussion Points**
- **Discussion:** Is the created structure sufficient for basic survival gameplay?
- **Scrum Practice:** At the end of each Sprint, we check if we met the goals and what could be improved.
- **Feedback:** Should we add new elements, such as more resources or health restoration options?

#### Sprint 2: Adding Threats and Choices

**2.1 Code Writing**
- **Goal:** Add choices for the player and simulate threats, like random events that can decrease health.

**2.2 Discussion Points**
- **Discussion:** How do we add tension and threats to make the game more engaging? Should we include random events, like health recovery or resource increases?
- **Scrum Practice:** Are there suggestions on improving this iteration, such as adding more choices or changing the probability of events?
- **Feedback:** What have we learned from adding threats, and how does it affect the game?

#### Sprint 3: Expanding the Game and Improving Choices

**3.1 Code Writing**
- **Goal:** Add more choices and measure the player's actions against the game timeline.

**3.2 Discussion Points**
- **Discussion:** How do different choices affect the player's survival? Should we add more activities?
- **Scrum Practice:** How do daily discussions help the team make better decisions? Let’s discuss how Scrum practices helped us enhance the game.
- **Feedback:** What iterations should we add in the next Sprint to make the game more interesting and strategic?
