![](https://github.com/IlonaTymchuk/Technical-writing-portfolio/blob/main/LMS%20Usecase.drawio.png?raw=true)

The diagram illustrates the use cases inside the current Learning Management System (LMS).

# Actors

There are three actors in the system:

|Actor|Type|Description|
|:--|:--|:--|
|Student|Primary|Uses LMS for studying asynchronous online courses.|
|Admin|Secondary|Create, assign, manage, and delete the courses in the system.|
|Subject Matter Expert (SME)|Secondary|Helps students to perform tasks by giving feedback on their reports.|

# Use cases

There is a list of the use cases, actors can perform within the system:

1. **Get course assigned**

   Admin assigns courses to students based on their curriculum.

2. **Run course**

   Once a course is assigned, students can access lessons, tasks, and tests within the course.

3. **Complete course**

   Students finish all required activities in the course and pass the final assessment. 
   Three use cases could be required in the course:

   * **Study lessons**

     The content (text, images, video, and audio) that has to be studied.

   * **Perform tasks**

     Training activities performed outside the system and reported inside as a message with optional attachments (video, audio, images, or other files).
     To complete a task, students need to:

        * **Create a report:** open the report form and fill it according to the requirements.
        * **Send a report:** confirm sending the form to SMEs.
        * **Receive feedback:** SMEs check students’ reports, and respond with feedback; students receive notifications and read the feedback.
        * **Edit a report:** if the feedback is negative, students can improve the task performance, edit the report, and send it again.

   * **Complete tests**

     Students answer a series of questions with automatic checking to assess their knowledge after a specific lesson, module, or the entire course.

4. **Download a certificate**

   Upon completing a course, students have the option to download a certificate of course completion.