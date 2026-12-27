# Modelue-03 : Project Management life cyccle and Methodology

Understanding the Project Management Life Cycle and Project Management Methodologies is essential for becoming a successful Technical Project Manager.

* What is the Project Management Life Cycle?
    The Project Management Life Cycle is a series of phases that a project goes through from its beginning to its completion.
    In simple terms:

        Project Life Cycle = Initiation → Planning → Execution → Monitoring & Controlling → Closing

* Exploring the Phase of Project Life cycle

    ![alt text](images/image_05.png)

* Phase 1: Project Initiation
        
    Project initiation is the process of defining a new project and determining whether it is feasible and worth undertaking.
        
    Main activities:

        - Identify the business need.
        - Define project objectives.
        - Identify stakeholders.
        - Conduct feasibility analysis.
        - Define high-level project scope.
        - Prepare the Project Charter.
        - Obtain management approval.

Practical Example: 
        
    Oracle Database Migration. Your organization wants to migrate its banking CBS database from Oracle 11g RAC to Oracle 19c RAC. Your organization wants to migrate its banking CBS database from Oracle 11g RAC to Oracle 19c RAC. As a Technical Project Manager, you need to identify:

| Activity | Description |
|---|---|
| Business Need | Upgrade the existing database platform. |
| Objective | Migrate Oracle 11g to Oracle 19c. |
| Stakeholders | Management, DBA, Infrastructure, Application and Business teams. |
| Feasibility | Assess technical and business feasibility. |
| Deliverable | Approved Project Charter. |

* Phase 2: Project Planning

    Project planning involves determining how the project will be executed, monitored, controlled, and completed.

This is one of the most important phases of project management.

        Main activities:
        - Define detailed project scope.
        - Create Work Breakdown Structure (WBS).
        - Develop project schedules.
        - Estimate project costs.
        - Allocate resources.
        - Identify potential risks.
        - Develop communication plans.
        - Establish quality requirements.
        Practical Example: Oracle Database Migration
You need to prepare the following:

| Planning Area | Example |
|---|---|
| Scope | Migrate a 30 TB Oracle database. |
| Schedule | Prepare a migration timeline. |
| Resources | Oracle DBA, Linux Engineer, Storage Engineer. |
| Budget | Hardware, software and implementation costs. |
| Risk | Data loss, downtime, performance degradation. |
| Communication | Weekly project status reports. |
| Quality | Database validation and performance testing. |

Key Documents:

        - Project Management Plan
        - Work Breakdown Structure (WBS)
        - Project Schedule
        - Risk Register
        - Communication Plan
        - Resource Management Plan

Phase 3: Project Execution
Definition: Project execution is the phase where the project team performs the activities defined in the project plan to produce the required deliverables.

Main activities:

        - Assign tasks to team members.
        - Coordinate technical teams.
        - Manage project resources.
        - Communicate with stakeholders.
        - Execute project activities.
        - Manage project issues.
        - Maintain quality standards.
Practical Example: Oracle Database Migration

The DBA and infrastructure teams begin:

        1. Preparing Oracle 19c infrastructure.
        2. Configuring Oracle RAC and ASM.
        3. Preparing database migration.
        4. Performing database migration.
        5. Configuring Data Guard.
        6. Performing application connectivity testing.
Key Deliverable: Migrated and operational Oracle 19c database.

* Phase 4: Monitoring and Controlling
Definition: Monitoring and controlling involves tracking project progress, comparing actual performance against the project plan, identifying deviations, and taking corrective actions.

Important: Monitoring and controlling happen throughout project execution, and planning may also be updated when necessary.

Main activities:

        - Monitor project progress.
        - Track project milestones.
        - Monitor project costs.
        - Identify risks and issues.
        - Manage scope changes.
        - Monitor quality.
        - Prepare status reports.
        - Take corrective actions.

Practical Example: Oracle Database Migration. Suppose the migration project is scheduled for 30 days.
After 15 days, the project team discovers that storage configuration is delayed.

As a Technical Project Manager, you should:

        1. Identify the delay.
        2. Analyze its impact.
        3. Discuss the issue with the infrastructure team.
        4. Prepare a recovery plan.
        5. Update the project schedule if approved.
        6. Inform relevant stakeholders.
Key Documents:

        - Project Status Report
        - Risk Register
        - Issue Log
        - Change Request
        - Progress Dashboard

* Phase 5: Project Closing

Project closing is the process of formally completing the project, obtaining acceptance, handing over deliverables, and documenting lessons learned.

Main activities:

        - Obtain stakeholder acceptance.
        - Verify project deliverables.
        - Complete documentation.
        - Close contracts.
        - Release project resources.
        - Conduct lessons-learned meetings.
        - Prepare the final project report.
Practical Example: Oracle Database Migration

        After successful migration:
        1. Validate database integrity.
        2. Confirm application functionality.
        3. Obtain business approval.
        4. Hand over the database to the production DBA team.
        5. Complete technical documentation.
        6. Prepare the project closure report.

Key Deliverable: Project Closure Report.

# Project Management Methodology

    How will you manage and deliver the project? A Set of guiding principles and processes for owning a project through its life cycle.

# Different Types of Project Management Methodologies

# Waterfall Methodology

Waterfall is a traditional project management approach where work progresses through sequential phases. Each phase is generally completed before the next phase begins. 

        This is squential/linear approach.

        Requirements
            |
            ▼
        Design
            |
            ▼
        Development
            |
            ▼
        Testing
            |
            ▼
        Deployment
            |
            ▼
        Maintenance

![alt text](images/waterfall.png)

Example: Banking CBS infrastructure implementation.

When to use:

        - Requirements are clearly defined.
        - Scope is relatively stable.
        - Documentation and approvals are important.
        - Changes during implementation are limited.

# Agile Methodology 

Agile is an iterative and incremental approach to project management that emphasizes collaboration, continuous feedback, adaptability, and delivering value frequently. Instead of delivering everything at the end, teams deliver work in smaller increments.
Example: Developing a digital banking application.

![alt text](images/agile.png)


        Plan
        |
        ▼
        Design
        |
        ▼
        Develop
        |
        ▼
        Test
        |
        ▼
        Review
        |
        Improve
        |
        └──────► Next Iteration

![alt text](images/agile1.png)

| Comparison | Waterfall | Agile |
|---|---|---|
| Approach | Sequential | Iterative and incremental |
| Planning | Mostly upfront | Continuous and adaptive |
| Requirements | Usually defined upfront | Can evolve |
| Flexibility | Relatively low | High |
| Customer Feedback | Often at major milestones | Continuous |
| Testing | Often concentrated in later phases | Throughout iterations |
| Delivery | Usually at the end or major milestones | Frequent incremental delivery |
| Documentation | Typically extensive upfront | Just enough to support delivery |
| Risk Identification | Some risks may emerge late | Risks can be identified earlier through iterations |
| Change Management | More formal and potentially costly | More adaptive |
| Team Collaboration | Often phase-based | Continuous collaboration |
| Best Suited For | Stable requirements | Evolving requirements |


# Scrum Framework
    Scrum is an Agile framework used to manage complex work through short, fixed-length iterations  called Sprints. A Sprint typically lasts 1–4 weeks.

| Component | Meaning |
|---|---|
| Product Backlog | Prioritized list of required work. |
| Sprint Planning | Meeting to plan the Sprint. |
| Sprint Backlog | Work selected for the Sprint. |
| Daily Scrum | Short daily coordination meeting. |
| Sprint Review | Demonstration and inspection of completed work. |
| Sprint Retrospective | Meeting to identify improvements. |

Scrum roles:

        1. Product Owner
        2. Scrum Master
        3. Developers
Example: A team develops a mobile banking application.

        - Sprint 1: User registration.
        - Sprint 2: Login and authentication.
        - Sprint 3: Account balance inquiry.
        - Sprint 4: Fund transfer.

# Introduction to Lean and Six Sigma

Lean and Six Sigma are two important process improvement approaches used in project management, business operations, manufacturing, banking, and IT organizations. Both methodologies help organizations improve efficiency, reduce waste, minimize errors, and deliver better-quality products and services.

## What is Lean Methodology?
 Lean is a process improvement methodology that focuses on maximizing customer value while minimizing waste.

Lean means doing more with less by eliminating activities that do not add value.

Lean originated from the Toyota Production System (TPS), developed by Toyota.
Main Objectives of Lean

        1. Eliminate unnecessary activities.
        2. Reduce operational costs.
        3. Improve workflow efficiency.
        4. Reduce waiting time.
        5. Improve customer satisfaction.
        6. Deliver value faster.
        7. Continuously improve processes.

Example: Lean in IT Operations
Suppose your organization manages an Oracle Database environment with a manual database backup process.

The existing process:
- DBA manually checks database status.
- DBA manually executes backup scripts.
- DBA manually checks backup logs.
- DBA manually prepares backup reports.
- DBA manually sends reports to management.
This process involves repetitive activities and consumes valuable time.

## Five Principles of Lean

![alt text](images/lean_principles.png)

| Principle | Explanation | IT Example |
|---|---|---|
| 1. Identify Value | Understand what customers actually need. | Identify required CBS database services. |
| 2. Map Value Stream | Identify all activities involved in delivering value. | Map the database backup process. |
| 3. Create Flow | Make the process smooth and uninterrupted. | Automate database backup workflows. |
| 4. Establish Pull | Perform work based on actual demand. | Generate reports when required. |
| 5. Pursue Perfection | Continuously improve processes. | Regularly optimize database operations. |

* Practical Example

Suppose a banking application takes 20 minutes to process a particular report. After analyzing the workflow, you discover unnecessary SQL operations and repeated data processing. You optimize the SQL queries and remove redundant operations.The report now takes 5 minutes. This is an example of Lean process improvement.

## What is Six Sigma Methodology?
    
Six Sigma is a data-driven process improvement methodology that focuses on reducing defects, minimizing process variation, and improving quality.

In simple words: Six Sigma means using data and statistical techniques to identify problems, reduce errors, and improve process quality.

Six Sigma was developed at Motorola in the 1980s and became widely associated with General Electric.

Main Objectives
        1. Reduce defects.
        2. Minimize process variation.
        3. Improve product and service quality.
        4. Increase customer satisfaction.
        5. Improve process performance.
        6. Make decisions based on data.

## DMAIC – Five Phases of Six Sigma
        The most widely used Six Sigma improvement framework is called DMAIC.

DMAIC stands for:

- Define : Identify the problem, project objectives, customer requirements, and scope.
- Measure : Collect data to understand the current process performance.
- Analyze : Identify the root causes of the problem.
- Improve : Develop and implement solutions to eliminate the root causes.
- Control : Monitor the improved process to ensure that the problem does not return.

## Lean vs. Six Sigma

| Comparison | Lean | Six Sigma |
|---|---|---|
| Main Focus | Eliminate waste | Reduce defects and variation |
| Objective | Improve efficiency | Improve quality |
| Approach | Streamline workflow | Data-driven analysis |
| Primary Concern | Unnecessary activities | Process errors |
| Tools | Value Stream Mapping, 5S, Kaizen | DMAIC, Pareto Chart, Fishbone Diagram |
| Improvement | Faster processes | More consistent processes |
| Example | Automate manual backup activities | Reduce database backup failures |

## What is Lean Six Sigma?

Lean Six Sigma combines the strengths of both approaches.
    - Lean eliminates waste and improves process speed.
    - Six Sigma reduces defects and improves process quality.

Together, they help organizations improve efficiency and quality.

* Important Lean Six Sigma Tools

    | Tool | Purpose |
    |---|---|
    | 5S | Organize and maintain an efficient workplace. |
    | Kaizen | Continuous incremental improvement. |
    | Value Stream Mapping | Identify value-adding and non-value-adding activities. |
    | Fishbone Diagram | Identify possible root causes. |
    | Pareto Chart | Identify the most significant causes of problems. |
    | 5 Whys | Find the underlying cause of a problem. |
    | DMAIC | Structured process improvement framework. |
    | Control Chart | Monitor process variation over time. |

## Lean vs. Agile vs. Waterfall vs. Six Sigma

| Approach | Primary Focus | Example |
|---|---|---|
| Waterfall | Sequential project delivery | Oracle database migration |
| Agile | Iterative project delivery | Digital banking development |
| Lean | Eliminate waste | Automate database operations |
| Six Sigma | Reduce defects | Reduce CBS transaction failures |
