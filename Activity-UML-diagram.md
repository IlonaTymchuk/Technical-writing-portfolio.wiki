![](https://github.com/IlonaTymchuk/Technical-writing-portfolio/blob/main/Activity%20diagram%20wide.drawio.png?raw=true)

The diagram illustrates the students’ completing course activities.

1. Once the course is assigned to the students, they receive a notification, and the course card is displayed on the student’s home page.

2. The system checks whether the course has started or not. If the course is:

   * **Not started** - students can start it.
   * **Started** - students can open it.

3. The system checks if the course is finished. If the course is:

   * **Finished** - students can download the certificate of course completion.
   * **Not finished** - students can study the nearest available lesson.

4. Once students finish studying the lesson content, they need to take a test on its topic. If the test is:
   
   * **Failed** - students can't move on to the next activity; they can only go back to the lesson, repeat the content, and try to pass the test again.
   * **Passed** - students can:
      * Perform a task
      * Study the next lesson

5. When students complete the task of the lesson, they are required to create and send a report about their results.

6. Subject Matter Experts (SMEs) check students’ reports and provide feedback. If the feedback is:

   * **Negative** - students can improve their performance based on the feedback, edit the report, and send it again.
   * **Positive** - students can move on and study the next available lesson.

>[!Note]
>The activities from 4 to 6 repeat for each next lesson, except the last one.

7. When students receive positive feedback on the task after the last lesson, the final assessment becomes available. If the assessment is:

   * **Failed** - students can review the content of the previous lessons and retake the test, but not before 2 hours.
   * **Completed** - the course becomes completed as well, and students can download the certificate of completion.