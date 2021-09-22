# What is DMA?

DMA is a web app built to support data collection in multi-site education research projects. It is particularly useful if:

- Data is gathered by instructors at one or more institutions, and then shared with researchers who are at a different institution.
- The data needs to be deidentified before sharing it with the researchers.
- The data includes assignments or tests that are completed by all students as part of regular class work, and it is necessary to extract only the data from students who provide consent.
- Multiple measures are collected at different time points, potentially using different platforms (e.g., Canvas and Qualtrics). For example, there may be separae data files for the consent process, demographic information, and scores on class quizzes.

This situation can create a significant administrative burden on instructors or other staff at data collection sites. And if the data files are processed by hand, it also creates significant potential for human error. These errors may be particularly hard for the researchers to catch after the data have been deidentified.

DMA can help avoid these problems by automating this initial data processing. The researchers first configure the app, letting it know what data files to expect and what format they will be in. DMA can be used by instructors to automatically merge raw data files into a single document that is deidentified and where data from non-consenting students has been removed. This data file can then be shared with the researchers.

# What does DMA do?

## Step 1: Merging

Data a project may come from multiple systems:

- Canvas
- Qualtrics
- Institutional databases

In each of these systems, different information may be used to identify particular students

- Name
- E-mail
- Student ID

DMA uses a roster file to link up all the data from the same student.

[[/images/merge-diagram.png|Diagram of merging data]]

## Step 2: Checking Consent

Each student may or may not have provided consent for their data to be used for the project. If a student didn’t provide consent, their data should not be included in the file provided to the researchers. The app tracks which students provided consent, and removes the data for those who didn’t.

[[/images/merge-diagram.png|Diagram of checking consent]]

## Step 3: Deidentifying the Data

When properly configured, no personally identifying information is left in the data file provided to the researchers. However, it’s important to be able to link up all the data from the same student. A unique anonymous identifier is used for this purpose. The researchers can configure how this identifier is generated, and in principle it is possible to link up data from the same student across classes or in different terms.

[[/images/deidentification-diagram.png|Diagram of deidentifying data]]



