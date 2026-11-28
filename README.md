# Exam Questions

Public Sinhala question library for the personal Flutter government exam practice app.

The library is available at:

https://raw.githubusercontent.com/yasiruwg/ExamQuestions/main/index.json

The initial questions are illustrative samples, not official government exam material. Replace them using the desktop content editor as your question collection grows.

## Update content

1. Add or edit subjects, topics, subtopics and questions in Exam Content Studio.
2. Choose **Save for GitHub** and select the root folder of this cloned repository. The editor writes `index.json` and one JSON file per main topic under `topics/`.
3. Review the changes in GitHub Desktop or Git, commit, and push to `main`.
4. Tap **Refresh** in the Android practice app after GitHub serves the updated file.

No app rebuild is needed for question updates. GitHub's raw-file cache may take a short time to reflect a push.

## Format

```text
index.json
topics/
  patterns.json
  reading.json
```

`index.json` has `schemaVersion: 2`, the full topic hierarchy, direct question counts and topic file references. It contains no question text. The phone downloads this small file to display subjects and topics, then loads only the selected main-topic file when starting practice. A whole-subject selection loads that subject's main-topic files.

Each topic file has `schemaVersion: 1`, its owning `topicId`, and a `questions` array. It includes all subtopics under that main topic. MCQs have `type: "mcq"`, options and a zero-based `correctIndex`; reveal questions have `type: "reveal"` and `answer`. The `order` field preserves the editor's saved question order across files. Random mode shuffles the downloaded selection.

Questions assigned directly to a subject are exported to a separate file for that subject, preserving older content. Prefer assigning new questions to a main topic or subtopic.

Commit the index and changed topic files together. The index counts are checked against downloaded files. If a recent push causes a temporary cached-version mismatch, refresh and retry. Exports preserve unrelated files and obsolete topic files; only files referenced by the index are used.

Install Android app version 1.2.0 or later for this split format. The old single-file `questions.json` has been replaced by the index and topic files.
