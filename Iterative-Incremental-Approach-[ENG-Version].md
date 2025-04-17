# **Iterative/Incremental Approach**
![iterative-2885706869](https://github.com/user-attachments/assets/7e2a5204-a3f3-4b7b-b92c-1dd6dca58864)

### **Objective of the lesson:**

The objective is to introduce the different software development methods: the **Iterative** and **Incremental** approaches and the **Waterfall** method.

# **Theoretical Part:**

![image.png](attachment:8c2e117c-2def-482e-ad75-0d8571489134:1cb1020b-9f7c-45b4-925e-d93602d3a566.png)

### **Iterative approach**

Iterative approach means a cyclic iteration of software development. In this method, the project is divided into small parts and each part is developed several times, each time adding to and improving a previous version.

**Example:**

- Imagine you are building a house and you start with a small model. After each iteration, you improve the model by adding new details and improving the previous one.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/84a04aa0-102e-4c20-8883-4028e8b2e888/image.png)

### **Why use an iterative model? (When to Use the Iterative Model)**

- When requirements are clearly defined and easy to understand.
- When the software application is large scale.
- When changes are expected in the future.

### **Advantages of Iterative Model**

- Testing and debugging is easy with smaller iterations.
- Allows planning of parallel development activities.
- Well suited to projects where needs change.
- Risks are identified and resolved during iterations.
- Less time spent on documentation, more on design.

### Advantages of the iterative approach:

- Enables continuous evaluation and improvement.
- Provides early feedback.
- Provides feedback and feedback at an early stage. It allows for early feedback.

### 

##  **Task: Build a step-by-step "Mini Calculator" using the iterative method**.

### ### **Iteration 1 - Simple addition**.

- Write a program that asks the user for two numbers and returns their sum.
- Show the result to the user.

 **Time:** 10-15 min

 **Testing:**

- Manually check different combinations:
    - 2 + 3 → 5
    - 1 + 4 → 3
    - 0 + 0 → 0
- Are the results as expected?

###  **Iteration 2 - More transactions**.

- Add subtraction, multiplication and division.
- Create a menu of options (1. add, 2. subtract, 3. multiply, 4. divide).
- Test that everything works.

 **Time:** 10-15 min

 **Testing:**

- Check at least 1 example for each type of operation.
- Test division with integers and fractions.
- Describe if any of the results were unexpected.

###  **Iteration 3 - Input validation**.

- Verify that the user enters numbers.
- Avoid dividing by zero (don't divide by 0).

 **Time:** 10-15 min

 **Testing:**

- Enter a letter or a blank value → the program must not run together.
- Try to divide by zero → the program must give an error message.
- Test if all the previous functions of the function still work (regressions test).

###  **Iteration 4 - Logical addition**.

- Add a function "Show previous result" or create a list of all calculations.
- Possibility to display previous calculation or whole history.

 **Time:** 10-15 min

 **Testing:**

- Make several calculations in a row and see if the history is saved correctly.
- Check if the "Show previous result" function returns the correct value.
- Test all the tasks again (if the system remained stable).

### **What is an incremental process model? (What is the Incremental Process Model?)**.

![image.png](attachment:056289d1-240f-452f-8ec7-da8a3756b4f2:image.png)

An incremental process model means first creating a simple system based on a few basic functions, which are then delivered to the customer. Subsequently, further versions are developed and delivered in succession until the final system is complete.

### **Phases of Incremental Model **

1. **Requirement analysis:** In each phase, a plan is made for the next version only, not for the long-term project. This allows for flexible modifications, if necessary, based on the customer's requirements.
2. **Design & Development:** The development team first starts with the basic functions that can be used independently. Once ready, new features are added in subsequent releases. Typically, an iterative "Waterfall" model is used for development.
3. **Deployment and Testing:** After requirements gathering, the requirements are divided into versions, starting with version 1. Each subsequent version is built and tested and deployed to the client environment.
4. **Implementation:** The final version is delivered and finally implemented at the customer site.

**Example:**

- When building a house, you start with the foundation, then add walls, roofs, etc. until the house is completely finished.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/d0af5d3d-22e5-457a-ab19-5d6d2c611f32/image.png)

### **Types of Incremental Model**.

1. **Staged Delivery Model:** The project is developed in sections, with each section delivered separately.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/8e059f36-f99f-4a57-893a-a2eb55d71916/image.png)

1. **Parallel Development Model:** Different sub-components are developed in parallel. If resources are sufficient, this can reduce development time and accelerate time to market (TTM).

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/80b7180c-b742-4a41-83ac-62e42ca992fe/image.png)

### **Why use an incremental process model? (When to Use the Incremental Process Model)**

- Suitable when a project needs quick funding, involves risk, a complex programme or when early realisation of benefits is required.
- When requirements are known in advance.
- When projects have a long development period or use new technologies.
- Effective in reducing errors as key functions are tested from the start.
- Initial delivery costs are lower and resources can be allocated incrementally.
- Requires good planning and design, but overall cost is not lower.

### **Characteristics of Incremental Process Model**.

- System development is broken down into smaller projects.
- Subsystems are built incrementally to create the final system.
- Priority will be given to meeting priority requirements.
- The requirements of each incremental part are frozen as they are defined.

### **Advantages of Incremental Process Model **

- Rapid software delivery.
- The customer has a clear overview of the project progress.
- Changes are easier to make.
- Provides risk management support as versions are tested through iterations.
- Criteria and scope customisation is flexible and cheaper.
- Detection of errors is easier and the model is generally more cost-effective.

### **Disadvantages of Incremental Process Model **

- Needs a good team and proper planning.
- Repeated iterations can increase costs.
- Problems can arise in the design of the system if all the requirements are not clear from the start.
- Each iteration is self-contained and may not transition smoothly to the next stage.
- Fixing a fault in one component may require repeated fixes in other parts, which takes time and effort.

##  **Practical Exercise - Hospital Patient Management System (Incremental Model)**

###  **Objective:**

To implement an **incremental process model** by creating a step-by-step command-line application that manages hospital data (patients, doctors, appointments). New functionality will be added in each version.

###  **Increment 1 - Adding and viewing patients**.

**Functionality:**

- The user can:
    - Add a patient to the list (name, age).
    - View all patients.

 *Note: The data will be stored in a simple list.

 *Purpose: works independently, like a simple registration system.

###  **Increment 2 - Add and view doctors**.

**Functionality:**

- User can:
    - Add a doctor (name, specialty).
    - View the list of doctors.

 *Patient and doctor information is managed separately.

 *Objective:The system has been extended, but the previous part is still working.

###  **Increment 3 - Appointment management**.

**Functionality.

- User can:
    - Create an appointment by selecting a patient and a doctor.
    - View all appointments.

 *Appointments link two previously created parts.

 *Purpose: Functions are linked, logic is more complex.

###  **Increment 4 - Export option (optional)**.

**Functionality.

- Save all data to a .txt file.
- Option to reload data from file.

 *This section is suitable for extra work or for those who finish faster.

### **Waterfall method:**

The Waterfall or "batch" method is a traditional software development method where the entire project moves linearly from one stage to the next, starting with requirements gathering, then design, then development, testing and finally deployment. Once one stage is completed, there is no going back to the previous stage.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/f220dc88-409d-45a3-b7f2-83e4644b7bd0/image.png)

**Example:**

- Imagine you have a house plan and you start building exactly according to these instructions, moving from one step to the next with no way back.

### **Stages of the Waterfall Methodology**.

1. **Requirements:** Determine what the system needs to do and the scope of the project. This stage identifies the resources required, the role of each team member and the project schedule.
2. **Design:** Once the requirements have been gathered, the development of solutions that meet the requirements is started. This is where the precise tasks required in the project and the products to be delivered, whether software or physical, are defined.
3. **Implementation:** Once the design has been validated, the specifications are passed on to the developers to start development. This is where the plan is drawn up, the necessary data is collected and the tasks are distributed among the team members.
4. **Verification:** After development is complete, quality control begins, where all usage scenarios are tested to ensure that the software is fit for use.
5. **Maintenance:** After the product has been launched, customers may report any problems. The team will solve these problems and provide new software versions.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/43105aeb-d35c-4fcb-a7e7-0c8fcb868e03/04170c44-b52d-4977-aa14-63f42b241148.png)
    

### **Benefits of the Waterfall Methodology**.

- **Clear project structure:** A precise project plan ensures that the end goal is clearly visible and understandable to all.
- **Fixed costs:** The time and costs associated with the project are fixed at the outset.
- **Easy tracking:** Project progress is easy to monitor and manage, for example in a Gantt chart.
- **Repeatable process:** If a project is successful, the model can be used again for projects with similar requirements.
- **Comprehensive project documentation:** The Waterfall methodology provides a complete project overview that provides historical insight.
- **Improved risk management:** Upfront planning helps to reduce risk by detecting potential design problems before code is written.
- **Clear accountability and responsibility:** Each stage has clear objectives and deadlines, encouraging accountability.
- **Specifically guided execution for less-experienced teams:** Waterfall allows less-experienced members to follow specific instructions.
- **Less delays due to additional requirements:** As requirements are defined at the outset, there is no possibility of additional requirements during the project.

### **Limitations of the Waterfall Methodology**.

- **Longer delivery times:** The final delivery of the product may be delayed as the steps have to be followed in a fixed sequence.
- **Limited flexibility to innovate:** Unexpected changes may push the project back.
- **Limited possibilities for customer feedback:** Once the requirements phase is completed, the possibility for customer intervention is limited.
- **Rich demands:** As customer feedback is not active during the process, there may be many requests for change after launch.
- **Shifting deadlines:** If there are failures in one phase, the project may be halted until the problem is resolved.

## **Waterfall method:**

Sequential Construction:

- Gathering requirements:Defining size, rooms, materials.
- Designing: Developing plans and drawings.
- Construction: Building the house according to the plan.
- Design of plans, construction, planning, design, construction phase.
- Handing over: Handing over the house to the client.

## **Iterative Model:**

**Cyclical Construction:**

- Plan and prototype:Creation of a general plan and a mock-up of the house to evaluate the idea.
- Iteration 1: Foundation and frame erection, initial inspection and feedback.
- Iteration 2: Internal finishes, installation of windows and doors, secondary inspection, feedback and adjustments.
- Iteration 3: Finishing, landscaping, final inspection and remedial works.

## Incremental Model for Building Houses:

- **First increment (Foundation and frame):**
    - In the first stage, the foundation and the frame, which form the basic structure of the house, are built. This gives the client an idea of the size and initial shape of the building. Gathering feedback from the client is also important to confirm the basic structure before proceeding with further construction.
- **Another increment (Roof and walls):**
    - Next, the roof and exterior walls are added to give the building a more complete shape and protect it from the elements. With this incremental step, the client can better visualise the exterior appearance of the building and make minor adjustments if necessary.
- **Third increment (Interior finishing and communications):**
    - In the third stage, the electrical, plumbing and ventilation systems are installed, and the interior finishing (floors, walls, ceilings) is carried out. At this stage, the client can already use some of the rooms and test the functionality of the home, giving feedback if necessary.
- **Fourth increment (Finishing and outdoor areas):**
    - In the finishing phase, all the remaining finishing works are carried out, as well as landscaping and paths in the outdoor areas. The final defects will be corrected and the house will be prepared for final handover to the client.