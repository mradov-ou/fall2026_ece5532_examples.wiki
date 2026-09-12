Throughout the semester, Classroom50 will be used to manage homework submissions.
A video walkthrough of the process can be found here: [Youtube Link](https://youtu.be/-wleXhRMmaI)

- [Joining the GitHub Organization](#joining-the-github-organization)
- [Viewing Assignments in Classroom50](#viewing-assignments-in-classroom50)
- [Accepting New Assignments](#accepting-new-assignments)
- [Submitting Assignments](#submitting-assignments)

## Joining the GitHub Organization

Classroom50 is a third-party tool separate from GitHub that works by hosting students' assignment repositories in a GitHub organization.
Within that organization, a GitHub Team is used to group students for each semester, and the Team is synchronized with the Classroom50 system in the form of a Classroom roster.

In order to accept and submit homework assignments, students must both join the organization as well as the GitHub Team and corresponding Classroom roster.
The instructor will initialize the roster by inviting all students registered in the class at the beginning of the semester using their Oakland University email address.

When the instructor invites a student using an email address, the student will receive an email that looks like the below image:

![GitHub organization invitation email](https://github.com/user-attachments/assets/a77416fb-e7fe-45db-93c0-f3d5ffe2eb3a)

Clicking the join link will open a browser page to GitHub.
After confirming the invitation, the student should see something like this:

![After clicking the organization invitation link](https://github.com/user-attachments/assets/05b589fb-c643-4ae1-aada-9a18338998f4)

After joining the organization, everything should be ready to use the Classroom50 interface.

### Existing Students Joining New Classrooms

Students who have taken ECE 4532/5532 or ECE 6460 in Fall 2026 or later will not receive the above organization invitation link.
Instead, these existing students will be automatically added to the new semester's Classroom.

## Viewing Assignments in Classroom50

After joining the GitHub organization, going to the [Classroom50 website](https://classroom50.org) should show the `ou-git-classrooms` organization as an option to open:

![https://classroom50.org/](https://github.com/user-attachments/assets/4c3313c5-8cd1-4cf4-938a-b4d71ff98efd)

After opening the organization, or by going directly to the [organization's Classroom50 page](https://classroom50.org/ou-git-classrooms), the classroom for the current semester should appear, instead of the dummy Test Classroom shown here:

![You should see the semester's classroom at https://classroom50.org/ou-git-classrooms](https://github.com/user-attachments/assets/612f5209-6fd8-4c0a-b326-e604718a4222)

Clicking "View assignments" now should show no assignments at this point.
Assignments will be listed here after clicking their acceptance link, described in the next section.

## Accepting New Assignments

At prescribed times during the semester, new assignments will be released by the instructor sharing an acceptance link.
After clicking the acceptance link and confirming the acceptance on the subsequent web page, the student's private repository with the starting files for the assignment should be created, confirmed by an image like this:

![Successfully accepted assignment](https://github.com/user-attachments/assets/0940f053-0e2c-4fd7-8a97-57213a1d86bb)

Clicking "Open repository" goes to the GitHub page for the new assignment repository.
This is where you can look at the feedback pull request that the instructor will use to provide feedback and grades.
More on this in a later section.

![Accepted assignments appear in the Classroom](https://github.com/user-attachments/assets/b94b5b74-a969-4378-b89c-7dd747df0dca)

## Submitting Assignments

Before making an official submission for an assignment, follow this checklist.
This process is demonstrated in the walkthrough video [Youtube Link](https://youtu.be/-wleXhRMmaI)

- [Implement Code Changes](#implement-code-changes)
- [Commit and Push Code Changes](#commit-and-push-code-changes)
- [Submit the Assignment](#submit-the-assignment)
- [Wait for Grade](#wait-for-grade)
- [Make a Second Official Submission If Necessary](#make-a-second-official-submission-if-necessary)

### Implement Code Changes

Ensure the assignment requirements are met, and automated tests pass on your local machine. Keep in mind some assignments may not have automated tests.

### Commit and Push Code Changes

Make one or more Git commits with changes to the starting files and push them to the GitHub repository's main branch.
You can make as many commits as you like without triggering an official submission.
This is the best way to get feedback from the instructor if you are stuck on something, or just to save your progress.
Making multiple, small commits is usually a good software development practice anyway.

### Submit the Assignment

Once you are confident that your latest commit that you pushed to GitHub satisfies the assignments' requirements, you can officially submit the assignment.
This will trigger any automated tests in the cloud, the results of which are reported over email to both you and the instructor.

**WARNING: Double-check that your commits were actually pushed to GitHub before proceeding with this step. Only commits pushed to GitHub will be included in the submission!**

You will receive the results message at the email address associated with the GitHub account associated with the latest Git commit.
Depending on how you accepted the invitation to the GitHub organization, this email address may be a different one than the one that was sent the initial invitation.

The submission is done from the Linux command line.
Open a terminal, `cd` to the root folder of the assignment repository on your local machine, and then run the following command:

```bash
gh student submit
```

If successful, you should see `✓ Submission pushed` in the terminal, along with a timestamp and a URL to the latest commit on GitHub.
If this doesn't work, make sure you followed the GitHub CLI setup procedure in the README of the examples repository.
If you did follow the GitHub CLI setup procedure, try running the `gh auth login` command again, following the same procedure.

### Wait for Grade

After making an official submission, wait for the instructor to provide a baseline or final grade.
Between when you make an official submission and when the instructor provides a grade, you will not be able to make any more commits to your repository.

### Make a Second Official Submission If Necessary

If you get a perfect 100% on the first submission, then you are done!
If you do not get 100%, you will be able to make commits again and can work on the assignment some more to address the instructor's feedback, and then finally make a second official commit when you are ready.
Make the second submission by following the same procedure as for the first.

Before making changes after the first submission, synchronize your local clone of the assignment repository with GitHub by either running `git pull` or using GitKraken or another graphical Git tool of your choice.
This is necessary because the `gh student submit` command from the first submission automatically created one more commit on the main branch.
If you don't pull this commit onto your local main branch and make a separate, parallel commit on the same branch, you will encounter a conflict when you go to push this parallel commit.