# Feature Overview

The cisc-498 auto-grading tool is designed to enhance the educational experience in programming courses by automating the evaluation of student submissions. This guide provides an overview of its key features.

## User Authentication & Verification

The system manages user authentication, allowing instructors to share a code for students to join their courses. For further security, instructors manually add TAs by email address.
![register](https://github.com/duncanscanga/cisc-498/assets/84865436/89cb5293-172e-4229-a611-4225561208ab)
![add-ta](https://github.com/duncanscanga/cisc-498/assets/84865436/4621bd97-34a3-4870-88b4-dc73ecf1d14b)


## Submission & Assignment Management

### Student Submissions

Students can upload their code directly to the system, which associates each submission with their unique student ID.

![upload-assignment](https://github.com/duncanscanga/cisc-498/assets/84865436/3c5bc6cf-cec9-4d1b-900d-17fea7fc5362)


### Assignment Creation & Management

Instructors can create assignments specifying details such as name, due dates, grading criteria, and associated test cases.

![Screenshot 2024-03-25 at 11 30 07](https://github.com/duncanscanga/cisc-498/assets/84865436/37bc8dfa-3e52-4f1b-a8ce-0fa47540d380)
![Screenshot 2024-03-25 at 11 30 24](https://github.com/duncanscanga/cisc-498/assets/84865436/9a7d299e-e448-4c27-89d2-f7cf39b4e7e2)


## Code Evaluation & Feedback

### Pre-defined & Hidden Test Cases

Supports predefined input/output tests for evaluating code. Hidden test cases can be revealed post-deadline to ensure fairness.

![Screenshot 2024-03-25 at 11 30 53](https://github.com/duncanscanga/cisc-498/assets/84865436/5074d90e-eb0e-4fdc-b1c0-97a250f52ead)

![Screenshot 2024-03-25 at 11 31 44](https://github.com/duncanscanga/cisc-498/assets/84865436/a63c0f06-a941-4912-b367-d35d7377e70c)


### Real-time Compilation & Automated Testing

Implements real-time code compilation and automatically runs test cases against submissions, providing immediate feedback.

![Screenshot 2024-03-25 at 11 32 34](https://github.com/duncanscanga/cisc-498/assets/84865436/d513b916-7e7d-474c-adcc-555f8964e13d)
![Screenshot 2024-03-25 at 11 32 23](https://github.com/duncanscanga/cisc-498/assets/84865436/1f509a44-f7a2-4031-8d0e-2d38c564e00c)

### Manage Precision Errors For Output Comparison

Instructors can input a tolerance value to be used when comparing code output to account for precision errors in C.
![Screenshot 2024-03-25 at 14 49 58](https://github.com/duncanscanga/cisc-498/assets/84865436/e0c8727c-2f25-4cfd-93e5-b0a1ba761630)

![Screenshot 2024-03-25 at 14 50 13](https://github.com/duncanscanga/cisc-498/assets/84865436/cd3cd4bb-27ee-486a-87ab-69c8d4f9dc67)
![Screenshot 2024-03-25 at 14 50 32](https://github.com/duncanscanga/cisc-498/assets/84865436/9bfe20ef-ccdf-4142-952b-41f960bba77c)


## Roles, Permissions, and Data Management

### Distinct User Roles

Distinguishes between students, instructors, and TAs, each with tailored access and permissions.
![register](https://github.com/duncanscanga/cisc-498/assets/84865436/f418c2b2-b2fc-43b9-b204-edef63de66fb)



## Additional Features

### Plagiarism Detection

Integrates with tools like Moss for plagiarism detection, ensuring the originality of submissions.

![Screenshot 2024-03-25 at 11 34 38](https://github.com/duncanscanga/cisc-498/assets/84865436/7ee3c882-e423-4e10-b351-5975a96019ec)


### Export & Reporting

Facilitates the export of grades into a CSV file.

![Screenshot 2024-03-25 at 11 35 23](https://github.com/duncanscanga/cisc-498/assets/84865436/9f3f5732-77c4-4b18-81de-002a62c389b1)


### Customization & Extra Checks

Allows instructors to add custom checks for evaluating code, including comment blocks and variable names, ensuring a comprehensive assessment.



---

These features are designed to streamline the grading process, providing a seamless experience for both educators and students. For a detailed guide on using each feature, refer to our demo video

