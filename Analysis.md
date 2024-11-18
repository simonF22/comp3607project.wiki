# **Major Requirements:**

* Process ZIP files and extract Java code.
* Run test cases on the submitted code 
* Calculate scores.
* Generate PDF report.
* Provide feedback to help students understand errors.


***


# **Use Cases:**

### **Use Case: Submit Assignment for Evaluation**

Primary Actor: Student

Goal: To receive an evaluation report for their submitted Java code.

Steps:

* > The student selects and uploads a ZIP file containing their Java code.
* > The system validates the ZIP file.
* > The system evaluates the code against predefined test cases.
* > The system generates a PDF report containing:
  > 1. Test case results (passed/failed).
  >   1.  Corrective feedback for failed cases.
  >   1.  An overall score.
* > The student downloads the PDF report.

### **Use Case: Upload Assignment Specifications**

Primary Actor: Instructor

Goal: To configure the evaluation system for a specific assignment.

Steps:

* > The instructor logs into the system interface.
* > The instructor uploads the assignment specification, including:
   > 1.  Required functionality and expected outputs.
   > 1.  Predefined test cases and grading criteria.
* > The system validates the provided test cases and stores them for future evaluations.
* > The system confirms successful configuration to the instructor.

### **Use Case: Generate Feedback for Common Errors**

Primary Actor: System

Goal: To provide automated feedback for students to improve their code.

Steps:

* > The system detects coding errors during evaluation (compilation issues or failed test cases).
* > The system maps errors to predefined feedback templates.
* > The system includes the feedback in the PDF report under the corrective feedback section.


### **Use Case: View Evaluation Results**

Primary Actor: Instructor

Goal: To review the evaluation results for multiple student submissions.

Steps:

* > The instructor accesses the submissions dashboard.
* > The system displays a list of all evaluated submissions, including scores and feedback summaries.
* > The instructor selects a specific submission to view its detailed PDF report.
* > The instructor provides additional comments or overrides scores if needed.
* > The instructor finalizes and publishes scores to students.


***
# **Target Students:**

Students enrolled in Object-Oriented Programming 1, focusing on improving Java coding skills.