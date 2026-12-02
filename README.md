

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

## EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

## EXPERIMENT PROCEDURE
```
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.

Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.

Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.

For example:
Technique 1 – Straightforward Prompt

Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.

Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?

Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

## **STUDENT SUBMISSION FORMAT**
Each student/team should submit:

Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

```

# Engineering Problem Solving Using Prompt Chaining**

## **1. Project Title**

**AI-Based Smart Healthcare Monitoring System**

## **2. Problem Statement**

Traditional healthcare monitoring often requires patients to visit healthcare facilities for regular health assessments. Continuous monitoring can be difficult, especially for people living in remote areas.

An AI-based smart healthcare monitoring system can help collect patient health information, analyze the collected data, and identify unusual health conditions.

The proposed system uses IoT sensors, machine learning, and a web-based dashboard to monitor patient information and provide alerts when readings require attention.

**Objective:** To design a smart healthcare monitoring system that supports continuous health monitoring, data analysis, and timely notifications.

## **3. Selected Engineering Scenario**


The system consists of:

- IoT sensors for collecting health readings.
- Microcontroller for receiving sensor data.
- AI/ML model for analyzing collected information.
- Backend for processing and storing data.
- Web dashboard for displaying monitoring information.
- Alert system for notifying users about unusual readings.

## **4. Base Prompt (Naïve Prompt)**

A naïve prompt is a simple instruction that describes the engineering problem without detailed requirements or structured guidance.

**Prompt Used:**

```
Create an AI-based smart healthcare monitoring
system using IoT and machine learning.

Explain how to develop this project.
```

**Expected AI Output:**

> An AI-based smart healthcare monitoring system can use IoT sensors to collect patient health information. A microcontroller processes the sensor readings and sends them to a server. Machine learning can analyze the collected information, while a web dashboard displays the results. The system can also generate alerts when unusual readings are detected.

**Observation:** The response provides a general project idea but does not explain detailed requirements, architecture, algorithms, or implementation steps.

# **5. Apply Different Prompting Techniques**

Use at least four improved prompts for the same engineering problem.

### **Technique 1 – Straightforward Prompting**

**Definition:** Gives the AI a direct and clear instruction describing the task.

**Prompt Used:**

```
Act as an IoT project developer.

Suggest a method to develop an AI-based smart
healthcare monitoring system.

Include the required hardware, software,
system functionality, and implementation steps.

Use beginner-friendly explanations.
```

**Sample AI Output:**

> The system can be developed using an ESP32 microcontroller and suitable health-monitoring sensors. The sensors collect patient readings and transmit them to a backend server. A machine learning model analyzes the data, and a web dashboard displays the results. An alert mechanism can notify users when readings fall outside predefined safe ranges. The project can be implemented using Python, Flask, and a suitable database.

**Observation:** The straightforward prompt produces a more focused response with relevant technologies and implementation details.

### **Technique 2 – Role-Based Prompting**

**Definition:** Assigns a specific professional role to the AI to generate domain-oriented responses.

**Prompt Used:**

```
Act as a senior IoT and AI engineer with experience
in healthcare technology projects.

Design an AI-based smart healthcare monitoring system
for an undergraduate engineering project.

Explain:
1. System architecture
2. Hardware requirements
3. Software requirements
4. Data collection process
5. AI/ML integration
6. Expected project outcomes

Keep the solution practical and suitable for students.
```

**Sample AI Output:**

> As an IoT and AI engineer, I recommend a modular architecture consisting of four main layers:
>
> 1. **Data Collection Layer:** Sensors collect patient readings.
> 2. **Processing Layer:** ESP32 receives and transmits sensor information.
> 3. **AI Layer:** A machine learning model analyzes the collected readings.
> 4. **Application Layer:** A web dashboard displays the results and notifications.
>
> Python can be used for machine learning, Flask for backend development, and HTML, CSS, and JavaScript for the frontend.

**Observation:** The role-based prompt provides a more professional and technically organized response.

### **Technique 3 – Context-Based Prompting**

**Definition:** Provides background information, project objectives, and target users to help the AI generate relevant solutions.

**Prompt Used:**

```
You are helping a second-year computer science
engineering student develop a mini project.

The project is an AI-based smart healthcare
monitoring system.

The student has basic Python knowledge and wants
to develop a working prototype using affordable
hardware and open-source software.

Suggest a suitable project design.

Include the architecture, technology stack,
development stages, and expected results.
```

**Sample AI Output:**

> For a beginner-level engineering project, an affordable prototype can be developed using an ESP32, suitable sensor modules, Python, Flask, and an SQLite database.
>
> The project can be divided into five stages:
>
> 1. Collect sensor data.
> 2. Transmit data to the backend.
> 3. Store readings in a database.
> 4. Analyze readings using a basic ML model.
> 5. Display readings on a web dashboard.
>
> This approach reduces development complexity and allows students to demonstrate a complete working prototype.

**Observation:** Context-based prompting generates solutions that match the student's experience and available resources.

### **Technique 4 – Constraint-Based Prompting**

**Definition:** Provides specific restrictions or conditions that the AI must follow while generating its response.

**Prompt Used:**

```
Design an AI-based smart healthcare monitoring system
under the following constraints:

- Use Python as the primary programming language.
- Use open-source technologies.
- Keep hardware requirements affordable.
- Use Flask for backend development.
- Include a basic machine learning component.
- Avoid expensive cloud services.
- Divide the implementation into clear stages.

Provide the architecture and development plan.
```

**Sample AI Output:**

> The project can use the following technologies:
>
> \| Component | Technology |\
> \|---|---|\
> \| Programming | Python |\
> \| Controller | ESP32 |\
> \| Backend | Flask |\
> \| Database | SQLite |\
> \| Machine Learning | Scikit-learn |\
> \| Frontend | HTML, CSS, JavaScript |
>
> The development process begins with sensor integration, followed by backend development, database integration, ML model development, and dashboard implementation.
>
> The prototype can operate locally without requiring expensive cloud infrastructure.

**Observation:** Constraint-based prompting prevents unnecessary complexity and helps the AI produce solutions that match the project requirements.

### **Technique 5 – Output Format Prompting**

**Definition:** Instructs the AI to generate information in a specific structure, such as a table, numbered list, or technical report.

**Prompt Used:**

```
Prepare a technical project development plan
for an AI-based smart healthcare monitoring system.

Present the response using the following format:

1. Project Overview
2. Problem Statement
3. Objectives
4. Hardware Requirements
5. Software Requirements
6. System Architecture
7. Implementation Steps
8. Expected Results

Use simple technical language and organized headings.
```

**Sample AI Output:**

| Section          | Generated Information                          |
| ---------------- | ---------------------------------------------- |
| Project Overview | IoT-based healthcare monitoring                |
| Hardware         | ESP32 and suitable sensors                     |
| Software         | Python, Flask, SQLite                          |
| Architecture     | Sensor → Controller → Backend → Dashboard      |
| Implementation   | Data collection, processing, ML, visualization |
| Expected Result  | Real-time display and monitoring alerts        |

**Observation:** Output format prompting makes the response easy to understand, document, and present.

# **6. Prompt Chaining Implementation**

This is the most important part of the experiment.

Prompt chaining means dividing a complex engineering project into smaller tasks and completing them sequentially.

## **AI Healthcare Project – Prompt Chain**

**01**

**Problem Identification**

Identify the healthcare problem and define project objectives.

**02**

**Requirement Analysis**

Identify hardware, software, and functional requirements.

**03**

**System Architecture**

Design the components and their connections.

**04**

**Algorithm Design**

Develop the data processing and prediction logic.

**05**

**Flowchart**

Represent the complete working process.

**06**

**Python Code**

Generate code for individual modules.

**07**

**Testing**

Test components and evaluate results.

**08**

**Documentation**

Prepare the final project documentation.

## **Example Prompt Chain**

**Prompt 1 – Problem Identification**

```
Identify the major problems in traditional
healthcare monitoring.

Suggest how an AI-based IoT system can
address these problems.
```

**Prompt 2 – Requirement Analysis**

```
Based on the previously identified healthcare
problem, prepare the functional and non-functional
requirements for the proposed system.
```

**Prompt 3 – Architecture**

```
Using the requirements identified above,
design the system architecture.

Explain how sensors, ESP32, backend,
machine learning, and dashboard interact.
```

**Prompt 4 – Algorithm**

```
Based on the proposed architecture, develop
a basic algorithm for collecting sensor data,
analyzing readings, and generating alerts.

Include appropriate safety checks.
```

**Prompt 5 – Flowchart**

```
Create a flowchart representing the complete
healthcare monitoring workflow.

Include data collection, validation,
analysis, dashboard display, and alert generation.
```

**Prompt 6 – Python Code**

```
Based on the finalized algorithm, generate
Python code for the backend data processing module.

Include input validation, error handling,
and clear comments.
```

**Prompt 7 – Testing**

```
Prepare test cases for the healthcare monitoring
system.

Include normal readings, missing sensor data,
invalid inputs, and communication failures.

Provide expected results for each test case.
```

**Prompt 8 – Documentation**

```
Prepare a technical project report based on
the finalized architecture, algorithm, implementation,
and testing results.

Include introduction, objectives, methodology,
system architecture, implementation, results,
limitations, and conclusion.
```

**Important:** In actual implementation, pass the previous stage's approved output into the next prompt. Do not generate all eight stages independently.

# **7. Naïve Prompt vs Improved Prompt Evaluation**

The objective is to compare how prompt clarity influences AI-generated responses.

| Evaluation Criteria | Naïve Prompt                | Improved Prompts                    |
| ------------------- | --------------------------- | ----------------------------------- |
| Quality             | General information         | More structured information         |
| Accuracy            | May contain assumptions     | Better control through constraints  |
| Depth               | Limited explanation         | More detailed technical information |
| Relevance           | General project suggestions | Matches project requirements        |
| Organization        | Basic paragraphs            | Structured sections and tables      |

## **8. AI Response Evaluation Table**

Use this table to record the results from ChatGPT.

| Prompt Technique | Quality /5 | Accuracy /5 | Depth /5 |
| ---------------- | ---------- | ----------- | -------- |
| Naïve Prompt     | 2          | 3           | 2        |
| Straightforward  | 3          | 4           | 3        |
| Role-Based       | 4          | 4           | 4        |
| Context-Based    | 5          | 4           | 5        |
| Constraint-Based | 4          | 5           | 4        |
| Output Format    | 4          | 4           | 4        |

Illustrative scores only. Replace them with scores from your actual experiments.

# **9. Analysis and Observations**

1. Naïve prompts generate general project information but often lack technical details.
2. Straightforward prompts provide clearer instructions and more relevant responses.
3. Role-based prompts improve the professional and technical perspective.
4. Context-based prompts generate solutions that match the project requirements and target audience.
5. Constraint-based prompts help control the technology choices and project complexity.
6. Output format prompts improve readability and documentation.
7. Prompt chaining allows complex projects to be divided into manageable development stages.

**Does ChatGPT consistently provide better results with improved prompts?**

Generally, clear and well-structured prompts produce more relevant and detailed responses. However, a simple prompt may work equally well for straightforward tasks. Improved prompting does not guarantee correctness, so engineering validation is essential.

# **10. Final Selected Prompting Technique**



Recommended

**Prompt Chaining combined with Context-Based and Constraint-Based Prompting**



This combination is suitable because:

- Context-based prompting establishes the project requirements.
- Constraint-based prompting controls the technology and implementation limitations.
- Prompt chaining develops the project step by step.
- Each stage can be reviewed and corrected before moving to the next stage.

## **11. Refined / Final Prompt**

```
Act as a senior AI and IoT project engineer.

Help me develop an AI-based smart healthcare
monitoring system as an undergraduate engineering
project.

Project requirements:
- Use ESP32 and suitable health-monitoring sensors.
- Use Python for backend and machine learning.
- Use Flask for backend development.
- Use SQLite for data storage.
- Develop a web dashboard for monitoring.
- Include data validation and error handling.
- Keep the implementation affordable and beginner-friendly.

Develop the project through the following stages:

1. Problem Identification
2. Requirement Analysis
3. System Architecture
4. Algorithm Design
5. Flowchart
6. Python Implementation
7. Testing and Validation
8. Project Documentation

Complete each stage separately.
Use the approved output of one stage as the
input for the next stage.

Explain technical concepts clearly and avoid
unsupported assumptions.

Do not proceed to the next stage until the
current stage has been reviewed.
```

# **12. Engineering Validation**

AI-generated outputs should be validated before being used in the actual project.

| Validation Area | Verification Method                           |
| --------------- | --------------------------------------------- |
| Hardware        | Check sensor and controller compatibility.    |
| Software        | Run the generated code and identify errors.   |
| Architecture    | Verify data flow between components.          |
| Algorithm       | Test using sample and boundary inputs.        |
| Security        | Check authentication and data protection.     |
| Performance     | Measure response time and reliability.        |
| Results         | Compare actual outputs with expected results. |

For a healthcare project, sensor measurements and AI predictions must not be treated as medical diagnoses. Validate the prototype using appropriate test data and qualified supervision.

# **13. Student Submission Format**

Each student/team should submit the following:

| S.No. | Submission Requirements            |
| ----- | ---------------------------------- |
| 1     | Project Title                      |
| 2     | Problem Statement                  |
| 3     | Selected Engineering Scenario      |
| 4     | Base / Naïve Prompt                |
| 5     | Minimum Four Improved Prompts      |
| 6     | AI-Generated Outputs               |
| 7     | Prompt Chaining Workflow           |
| 8     | Comparison and Evaluation Table    |
| 9     | Analysis and Observations          |
| 10    | Final Selected Prompting Technique |
| 11    | Refined / Final Prompt             |
| 12    | Engineering Validation             |



**Conclusion**

This experiment demonstrates how prompt engineering can be used to solve real-world engineering problems through multiple AI interactions. By applying different prompting techniques and prompt chaining, students can transform a simple project idea into a structured engineering solution.

The experiment also highlights the importance of comparing naïve and improved prompts based on quality, accuracy, and depth. Finally, engineering validation ensures that AI-generated designs, algorithms, and code are practical and reliable.
```

## OUTPUT

## RESULT:
The prompt for the above said problem executed successfully
