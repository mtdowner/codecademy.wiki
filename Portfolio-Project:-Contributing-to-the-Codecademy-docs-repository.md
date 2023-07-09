# [Contributing to the Codecademy docs repository](https://www.codecademy.com/courses/learn-git/kanban_projects/contributing-to-the-codecademy-docs-repository)# 

In this project, you will create and submit an entry to [Codecademy Docs](https://www.codecademy.com/resources/docs) on a chosen topic.

**Example Entry**

Here is an example of a Codecademy Docs entry: [hashmaps in Java](https://www.codecademy.com/resources/docs/java/hashmap)

**Objectives**

- Clone the Codecademy Docs Repository onto your local machine.
- Create an entry in Markdown on your local machine.
- Create a pull request to add your entry to Codecademy Docs.
- Sign the Contributor License Agreement (CLA).
- Revise your entry based on the feedback of the members of the Codecademy Content Team.

**Prerequisites**

GitHub
Reasonable understanding of [Markdown](https://www.codecademy.com/resources/docs/markdown)

To contribute to Codecademy Docs, you will need a copy of the Codecademy Docs Repository on your local machine. Use Git version control to obtain this copy. If you need help with Git, check out this [cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf). You will create an entry on your local machine using your preferred text editor (we recommend VSCode however).

- [How to Contribute to Codecademy Docs](https://dev.to/codecademy/how-to-contribute-to-codecademy-docs-1a77)
- [Markdown](https://www.codecademy.com/resources/docs/markdown)
- [GitHub official docs](https://docs.github.com/en)
- [VSCode](https://code.visualstudio.com/)

## Project Tasks
Keep track of your progress by dragging each task from "To Do" to "In Progress" to "Done" as you work on them. You can also click on a task to see more information about it.

To do:

- [x] Create a local copy of the Codecademy Docs repo

To obtain a local copy of the repository, you will fork it and then clone it onto your local machine. This will create a folder called “docs” that has every entry created as well as some metadata. If you’ve done this step before, sync your fork and pull to ensure your forked repo is up to date with the official repository.

- [ ] Browse available issues and select one to work on

The Codecademy team and community request entries by opening GitHub issues. To contribute an entry, browse through the open issues and select an available one that appeals to your knowledge and skill set. Make sure there’s no one assigned already! Leave a comment requesting to work on the issue, and someone from the Codecademy Content Team will assign it to you. We recommend you only work on one entry at a time, especially for your first contribution.

- [ ] Begin planning your write-up

Once you have been assigned an issue, you can start planning your write-up. Research your topic by reviewing any relevant material on it (this includes official documentation, books, your own past work, etc…).

- [ ] Create a separate branch in the forked repository

To work on a Docs entry, you must do this from a separate branch on your copy of the repo. This is because maintainers and reviewers might want to test your changes on their own forks, which they won’t be able to do if your branch is also called main. It is also considered good practice when working on an open-source project to create a separate branch to work on to avoid conflicts with other contributors.

- [ ] Create the Markdown file for your entry

Codecademy Docs entries are contained in the “content” folder in the “docs” directory. To create a Markdown file for your entry, you must first create a directory of the same name as your Markdown file. Then you will create the Markdown file in that directory. Follow these steps:

- Inside “content”, open the folder that contains the language or framework that is relevant to your topic.
- Then open the folder called “concepts”.
- Keep going through the directories until you see a folder for a similar topic.
- Create the Markdown file of your entry in that folder.

Note: Your submission will not be accepted if your Markdown file and the containing folder have different names.

For example, if you’re working on a doc about `Math.sin()` in Java, you will create a directory called `sin` with the following full path:

> `docs/content/java/concepts/math-methods/terms/sin`

You will then create a Markdown file called sin.md with the following full path:

> `docs/content/java/concepts/math-methods/terms/sin/sin.Md`

- [ ] Write your entry

Your Markdown file contains all of the information regarding your topic. For an entry to be properly indexed, the Markdown file must contain metadata that describes the topic, the relevant subject, the catalog tag, and the search keywords that will lead to your doc. All of this data must be included at the very top of the Markdown file in the following format:


Title: Doc title

Description: Brief, one-sentence, description of the doc.

Subjects: Relevant subject in list form (could be computer science, web dev, app dev, etc...).

Tags: Relevant tags in list form.

CatalogContent: Relevant catalog content in list form.


This information will not appear on the docs entry. It is used internally for cataloging purposes at Codecademy.

Example for doc entry on Java `abs()` function:

- - -
Title: '.abs()'

Description: 'Returns the absolute value of the argument.'

Subjects:
  - 'Computer Science'

Tags:
  - 'Methods'
  - 'Arithmetic'

CatalogContent:
  - 'learn-java'
  - 'paths/computer-science'

Note: If this metadata is not included in the Markdown file, your entry will not be approved!

- [ ] Revise your entry

Before you submit your entry for review, proofread it to ensure that it is technically and grammatically correct. You can use apps such as [Grammarly](https://app.grammarly.com/) (or any other such app) to check your work for correct spelling and grammar.

- [ ] Commit the changes on the separate branch

Stage the files for commit by using the add command in the CLI, then commit them. Remember to add a message briefly describing what you did.

- [ ] Push your changes to the separate branch

In this step, you will upload your files to your forked repo by “pushing” them to the separate branch.

- [ ] Create a pull-request

Once your file has been pushed to the remote repository, you will create a pull request which will indicate that your file is ready for review. You will do this from the forked repository on GitHub.

- [ ] Revise your entry

Once you have created a pull request, your entry will be reviewed by at least two members of the Codecademy Content Team. You will be given feedback with suggestions for edits for your entry. Once you revise your entry according to the suggestions, your entry will be reviewed again. This process will repeat until the Content Team feels your entry is satisfactory. After which they will approve it and merge it into the official Codecademy Docs repo. Your entry will now be visible on the Codecademy Docs website.
