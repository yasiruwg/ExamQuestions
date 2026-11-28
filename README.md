# Exam Questions

Public Sinhala question library for the personal Flutter government exam practice app.

The library is available at:

https://raw.githubusercontent.com/yasiruwg/ExamQuestions/main/questions.json

The initial questions are illustrative samples, not official government exam material. Replace them using the desktop content editor as your question collection grows.

## Update content

1. Add or edit subjects, topics, subtopics and questions in Exam Content Studio.
2. Choose **Save for GitHub** and save `questions.json` at the root of this cloned repository.
3. Review the changes in GitHub Desktop or Git, commit, and push to `main`.
4. Tap **Refresh** in the Android practice app after GitHub serves the updated file.

No app rebuild is needed for question updates. GitHub's raw-file cache may take a short time to reflect a push.

## Format

The UTF-8 JSON has `schemaVersion: 1`, a `topics` array and a `questions` array. A topic with `parentId: null` is a subject. Further parent links define main topics and subtopics. MCQ questions use `type: "mcq"`, an `options` array and a zero-based `correctIndex`. Other questions use `type: "reveal"` and an `answer` string.

The order of the questions array is the practice order. Random practice shuffles a copy without changing the file.
