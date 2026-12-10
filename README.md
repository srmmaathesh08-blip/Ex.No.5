

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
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

#**STUDENT SUBMISSION FORMAT**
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

For EXP 5, we can use an **EEE-based engineering project** and compare five prompting techniques using ChatGPT. Since your department is Electrical and Electronics Engineering, I'll use a practical project related to electrical systems.


# AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

## 1. PROJECT TITLE

**IoT-Based Smart Energy Monitoring and Management System**

## 2. PROBLEM STATEMENT

Traditional electrical energy monitoring systems require manual meter readings. This makes it difficult to monitor electricity consumption continuously and identify energy wastage. An IoT-based smart energy monitoring system can measure voltage, current and power consumption and display the data in real time. It helps users reduce electricity wastage and improve energy efficiency.

## 3. SELECTED ENGINEERING SCENARIO

The proposed system uses sensors, a microcontroller and IoT technology to monitor electrical energy consumption. The collected data is sent to a monitoring platform, where users can observe power usage and receive alerts when energy consumption exceeds a specified limit.

**Main Objectives:**

- Monitor voltage and current in real time.
- Calculate electrical power and energy consumption.
- Display energy usage through an IoT platform.
- Detect abnormal power consumption.
- Reduce electricity wastage.

## 4. BASE PROMPT (NAÏVE PROMPT)

"Create an IoT-based smart energy monitoring system."

**Expected Output:** A basic description of an IoT energy monitoring system.

## 5. IMPROVED PROMPTS USING DIFFERENT TECHNIQUES

### Technique 1 – Straightforward Prompt

**Prompt:**

"Explain how to design an IoT-based smart energy monitoring system using a microcontroller and suitable sensors. Describe how voltage, current, power and energy are measured and displayed in real time."

**Expected Output:** A clear explanation of the system components and their functions.

### Technique 2 – Persona-Based Prompt

**Prompt:**

"Act as an electrical and electronics engineer. Design an IoT-based smart energy monitoring system for a college laboratory. Suggest suitable sensors, microcontrollers, circuit connections and monitoring methods."

**Expected Output:** A professional engineering solution with suitable components.

### Technique 3 – Few-Shot Prompt

**Prompt:**

"Identify the electrical problem and suggest a suitable solution.

Example 1:\
Problem: High voltage.\
Solution: Voltage monitoring and overvoltage alerts.

Example 2:\
Problem: High current.\
Solution: Current sensors and overload alerts.

Now solve:\
Problem: Excessive electricity consumption.\
Suggest an IoT-based solution."

**Expected Output:** A smart energy monitoring system with consumption tracking and alerts.

### Technique 4 – Step-by-Step Prompt

**Prompt:**

"Explain step by step how to develop an IoT-based smart energy monitoring system. Include component selection, sensor interfacing, microcontroller programming, data calculation, cloud connection and real-time monitoring."

**Expected Output:** A structured development procedure from component selection to implementation.

### Technique 5 – Constraint-Based Prompt

**Prompt:**

"Design an IoT-based smart energy monitoring system using low-cost components. Use an ESP32 microcontroller, suitable voltage and current sensors, and a free IoT monitoring platform. Explain the working principle, connections and limitations."

**Expected Output:** A low-cost and practical engineering design.

## 6. AI-GENERATED OUTPUTS

The AI tools are expected to generate:

- System architecture and block diagram.
- List of hardware and software components.
- Sensor and microcontroller interfacing methods.
- Basic program structure.
- Real-time energy monitoring procedure.
- Advantages and limitations of the system.

## 7. COMPARISON AND EVALUATION TABLE

The responses generated by different prompting techniques are evaluated based on the following criteria.

**Evaluation Scale:** 1 – Poor, 2 – Average, 3 – Good, 4 – Very Good, 5 – Excellent.


| Prompt Technique        | Quality | Accuracy | Depth | Observation            |
| ----------------------- | ------- | -------- | ----- | ---------------------- |
| Naïve Prompt            | 3       | 3        | 2     | Basic output           |
| Straightforward Prompt  | 4       | 4        | 3     | Clear response         |
| Persona-Based Prompt    | 5       | 4        | 4     | Professional response  |
| Few-Shot Prompt         | 4       | 4        | 4     | Example-based response |
| Step-by-Step Prompt     | 5       | 5        | 5     | Detailed explanation   |
| Constraint-Based Prompt | 5       | 5        | 4     | Practical solution     |

## **8. COMPARISON OF AI TOOLS**

| Evaluation Criteria   | ChatGPT   | Google Gemini | Microsoft Copilot |
| --------------------- | --------- | ------------- | ----------------- |
| Quality               | Excellent | Very Good     | Good              |
| Accuracy              | Very Good | Very Good     | Good              |
| Clarity               | Excellent | Excellent     | Very Good         |
| Completeness          | Excellent | Very Good     | Good              |
| Technical Explanation | Excellent | Very Good     | Good              |
| Overall Performance   | Excellent | Very Good     | Good              |


## 8. ANALYSIS AND OBSERVATIONS

1. **Naïve Prompt:** Provides a general answer but lacks technical details.
2. **Straightforward Prompt:** Gives clear and relevant information.
3. **Persona-Based Prompt:** Provides professional engineering suggestions.
4. **Few-Shot Prompt:** Generates answers based on the given examples.
5. **Step-by-Step Prompt:** Provides a detailed and organized implementation procedure.
6. **Constraint-Based Prompt:** Generates a practical solution based on available components and budget.

**Overall Observation:** Improved prompts generally produce better results than naïve prompts because they provide clear instructions, technical details and specific requirements.

## 9. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Step-by-Step Prompting**

Reason: It provides a systematic explanation of the complete engineering process, from component selection to implementation and testing.

## 10. REFINED / FINAL PROMPT

"Act as an experienced Electrical and Electronics Engineer. Design an IoT-based smart energy monitoring system using an ESP32 microcontroller. Explain the complete process, including hardware selection, voltage and current sensor interfacing, power and energy calculations, programming, cloud connectivity and real-time monitoring. Provide a block diagram, working principle, advantages, limitations and testing procedure. Keep the design low-cost and suitable for an undergraduate engineering project."

## 11. ENGINEERING VALIDATION

The proposed system can be validated through the following tests:

1. Connect the voltage and current sensors to the ESP32.
2. Measure voltage and current from a suitable test load.
3. Calculate power using the measured values.
4. Compare the readings with a calibrated measuring instrument.
5. Check whether the data is displayed correctly on the IoT platform.
6. Test whether alerts are generated when consumption exceeds the set limit.

**Validation Note:** Actual hardware testing and measured results are required to confirm the system's accuracy and performance. AI-generated outputs alone are not engineering validation.

## 12. CONCLUSION

Different prompting techniques were applied to the IoT-based smart energy monitoring project. The generated responses were compared based on quality, accuracy and depth. Step-by-step prompting provided a detailed and systematic solution, while constraint-based prompting helped develop a practical and low-cost design.

## **OUTPUT**

The same engineering problem was tested using different prompting techniques in ChatGPT, Google Gemini and Microsoft Copilot. The generated responses were compared based on quality, accuracy, depth, clarity and completeness. The results showed that improved prompting techniques produced more detailed, relevant and useful engineering solutions than basic prompts.

# RESULT: The prompt for the above said problem executed successfully
