# Waterfall Methodology

## What is Waterfall Methodology?

Waterfall, also known as the "cascade" or "waterfall" model of software development, is one of the methodologies used in [project management](https://kokoc.com/blog/upravlenie-proektami-chto-eto).

The waterfall model is based on sequential phases of development. In this model, it is not allowed to go back to previous phases or skip between phases.

![Waterfall Model](https://github.com/user-attachments/assets/20fc5399-041a-44f4-9166-92bb5de338f7)

In different versions of the methodology, there may be more or fewer phases. For example, the first phase could be the design of the product idea, followed by the formulation of requirements. After testing, there is almost always the elimination of identified defects, and so on. However, the most important thing is that the next phase begins only after the previous phase is successfully completed.

### Features of the Waterfall Development Model

Unlike other methodologies, Waterfall's main feature is its lack of flexibility. In Agile or Scrum, phases can proceed in parallel, and almost all changes and rollbacks to earlier phases are possible. For example, parts of the product can be installed and tested long before the entire system is developed. Software can be “fine-tuned” and redesigned during the process.

Thus, design plays one of the main roles in the Waterfall model. In design, all possible scenarios must be considered and errors eliminated. One design error can derail the entire project: there is no [intermediate testing](https://kokoc.com/blog/a-b-testirovanie-chto-eto-takoe-etapy-i-instrumenty/), testing is done on the finished product.

It’s like building an airplane: if the designer and planner have miscalculated the fuselage strength, it only becomes apparent during testing when the plane takes off and falls apart in the air, to put it most dramatically.

## How Waterfall Works

1. **Requirements Definition**: Technical (essentially [TOR preparation](https://kokoc.com/blog/tz-na-razrabotku-sajta-primer) for programmers), financial (budget determination), and time-related (project timelines) requirements. Broadly speaking, it should be like this: a game where the hero runs and shoots enemies, budget one million dollars, timeline 24 months. But more accurately, of course.
   
2. **Design**: In this phase, all requirements are packed into documentation. For programmers, this includes the game logic, hero design, etc. Design is one of the longest development phases in the Waterfall model. We’ve already mentioned the cost of errors.

3. **Implementation**: Actually, [writing the code](https://kokoc.com/blog/yazyk-programmirovaniya) according to the documentation developed in the previous phases.

4. **Integration**: Connecting parts of the program into a unified whole.

5. **Testing**: Checking the finished game for errors. It would be more accurate to call this phase the “acceptance” phase: all identified errors are fixed either by testers or by the programming team in the testing department. No one sends anything for review: remember, it’s not possible to go back to earlier phases.

6. **Deployment**: Broadly speaking, this refers to bringing the product to market and installing it on end-user devices (if we’re talking about a boxed version) or making it available in the cloud (if we’re talking about a SaaS model).

7. **Technical Support**: Maintaining the product in operation: [releases](https://kokoc.com/blog/redizajn-sajta), bug fixes, etc.

## Advantages and Disadvantages of the Waterfall Model

### Advantages:

- **Clear structure and documentation**: Waterfall ensures that all phases are well-defined, and documentation is usually created early in the process, which can make tracking progress easier.

### Disadvantages:

1. **Inflexibility**: The most important disadvantage is the inability to make changes once the development process has started. If the client realizes halfway through the project that they want to add new functionality to the software, everything needs to be redone. There is zero flexibility.
   
2. **Long and Expensive**: Compared to agile methodologies, Waterfall is longer and more expensive.

3. **One Product, One Project**: Development cannot be extended to other software. There’s no versatility or ability to use project templates. Hence...

   ... **long and expensive**. A simple example: a single house project can be used to build as many houses as you want. But here, it’s not possible: one program – one project, so it’s more expensive and longer.

4. **Need for Many Employees**: Requires a large team: developers, designers, [analysts](https://kokoc.com/blog/web/), [programmers](https://kokoc.com/blog/python-razrabotchik-kto-eto/), [testers](https://kokoc.com/blog/kto-takoj-testirovshchik/), etc.

5. **Critical Dependency on Design and Documentation Quality**: The success of the whole project is critically dependent on the quality of the design and documentation development.

6. **Testing Happens at the End**: If fatal errors are discovered, everything must be redone from the beginning.

7. **Excessive Bureaucracy**: Often, parameters like labor costs, workload, and other factors that are unrelated to product quality take precedence over software quality and customer satisfaction.

8. **No Room for Improvisation**: If one of the team members has an idea for improving the product, it is not possible to implement it.
