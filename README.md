<p align="right"><a href="README.es.md">Español</a></p>

# ISC2 CC Trainer Pro

[Open the trainer on GitHub Pages](https://iclexi.github.io/CC-Trainer/) · Single-file HTML and JavaScript

An independent study tool for ISC2 Certified in Cybersecurity. It generates 1,000 practice questions from original templates. Study by domain, take an adaptive practice exam and review explanations and local score history.

## How To Use

1. Open [the trainer](index.html) locally or use [GitHub Pages](https://iclexi.github.io/CC-Trainer/).
2. Enter a test name.
3. Use `Exam Mode` for the timed no-feedback experience.
4. Use `Study Mode`, `Domain Drill`, or `Weak Drill` for practice.
5. Review your final score, weak domains, missed questions, and justifications.
6. Use `Export` if you want to back up local progress.

![Study Mode with a fictional candidate](docs/study.png)

## Finish a review with 12 previously missed questions

I prepared a test backup with 12 different questions missed once each. After I opened `Weak Drill` and answered all 12, the previous version left the question panel empty. The browser retained all 24 recorded answers, but the history showed no completed attempt.

I changed the selection so that previously missed questions come first. Once those run out, the trainer fills the rest of the 35 slots from the question bank, excluding items already shown in that attempt.

The automated test always picked the first option. The screenshot shows eight correct answers out of 35 and `Attempt complete`. The attempt was still in the history after a reload. I repeated the test with 34 and 35 previously missed items. In all three runs I counted 35 distinct question IDs and restored the attempt from the `Export` file.

![Completed Weak Drill with eight correct answers out of 35 in the automated test](docs/weak-drill-complete.png)

## Restore progress

**Import** reads a progress backup created by **Export**. The trainer has a built-in question bank. To practice with questions of your own, see the [Cyber Quiz Lab format](https://github.com/iClexi/cyber-quiz-lab/blob/main/README.md).

### 1. Save a copy before importing

Open **Local History** and choose **Export**. Keep the JSON file intact. It contains attempts in `attempts`, question statistics in `stats` and the profile in `profile`. Use the same trainer version to restore it. Records with matching keys are updated and the profile is restored.

I tested two fictional profiles with the same attempt ID. I exported the `Demo A` backup with three correct answers out of four. Its `percent` value was `75`.

### 2. Spot an impossible score

In a test copy I changed only `percent` to `100`. The previous version accepted the file because the percentage fell within the allowed range. The history showed 100% for three correct answers out of four.

![Before the fix, the history shows an incorrect score of 100%](docs/history-with-inconsistent-score.png)

### 3. Preserve saved records on error

I changed validation to compare the percentage with the correct and total counts, using the same rounding as the trainer uses when saving. It also checks that attempt dates and the time a question was last seen are valid browser dates.

I loaded `Demo B` with one correct answer out of four. When I selected the inconsistent file under **Import**, the browser displayed this message.

> Could not import progress. Choose an intact JSON backup from Export, not a question bank. Your saved progress is unchanged.

I dismissed the warning. The history still showed `Demo B` at 25%. I compared the attempts, statistics and profile stored in the browser. All three retained their previous values. I repeated the check with incomplete JSON and with a question bank.

![The second test profile remains in the history after the import warning is dismissed](docs/history-after-rejected-import.png)

If the backup includes a breakdown by domain, the trainer also checks each percentage and adds up the correct answers and question counts. Both sums must match the attempt. I set a domain with one correct answer out of two to 100% while keeping the overall score at 75%. The import stopped and all three data sets retained their original values.

### 4. Restore the original backup

I selected the intact `Demo A` export under **Import**. After the `Progress imported.` message, I reloaded the page. The same attempt now showed 75% again. All three sets of records matched the ones saved before the test.

![Mobile history after restoring the original Demo A backup and refreshing](docs/history-after-restoring-export.png)

In another test I imported two statistics separately, one with the ID `7` and the other with `"7"`. The browser treats a number and a string as different keys. Previously, exporting kept only one row. After the fix I reloaded the page and the downloaded backup contained both rows and all five recorded answers.

A backup saves recorded attempts and statistics. It cannot resume a session in progress. If a question’s counter reaches the largest safe integer in JavaScript, the trainer displays a warning. The answer counts toward the attempt and the question retains its previous statistics.

## Local Use

Download `index.html` and open it directly in a browser. Everything is embedded in one file, so no server is required.

## Notes

- The questions follow public ISC2 CC exam topics. They are practice material and do not include official exam questions.
- The app stores attempts locally in the browser.
- Exam Mode intentionally hides correctness and explanations until the final review.
- The [third-party notices](THIRD_PARTY_NOTICES.txt) are also in the `index.html` source under `third-party-notices`.
