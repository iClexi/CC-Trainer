<p align="right"><a href="README.es.md">Español</a></p>

# ISC2 CC Trainer Pro

![Status](https://img.shields.io/badge/status-ready-007c78?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-single_file-e34f26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-embedded-f7df1e?style=for-the-badge&logo=javascript&logoColor=111)
[Open the trainer on GitHub Pages](https://iclexi.github.io/CC-Trainer/)

An independent study tool for ISC2 Certified in Cybersecurity. It generates 1,000 practice questions from original templates. Study by domain, take an adaptive practice exam and review explanations and local score history.

## How To Use

1. Open [the trainer](index.html) locally or use [GitHub Pages](https://iclexi.github.io/CC-Trainer/).
2. Enter your candidate name.
3. Use `Exam Mode` for the timed no-feedback experience.
4. Use `Study Mode`, `Domain Drill`, or `Weak Drill` for practice.
5. Review your final score, weak domains, missed questions, and justifications.
6. Use `Export` if you want to back up local progress.

![Study Mode with a fictional candidate](docs/study.png)

## Restore progress

Choose **Export** first to keep a copy of your current work. Use **Import** with that JSON backup in the same version of the trainer. It contains `attempts`, `stats` and `profile`. Records with matching keys are updated and the profile is restored. The original question bank stays embedded in the application.

I tested a broken JSON file, a question bank and malformed progress records. The warning leaves the saved progress intact. Select the intact backup again and look for `Progress imported.` Check the candidate name and **Local History** before continuing.

## Local Use

Download `index.html` and open it directly in a browser. Everything is embedded in one file, so no server is required.

## Notes

- The questions follow public ISC2 CC exam topics. They are practice material and do not include official exam questions.
- The app stores attempts locally in the browser.
- Exam Mode intentionally hides correctness and explanations until the final review.
- The [third-party notices](THIRD_PARTY_NOTICES.txt) are also in the `index.html` source under `third-party-notices`.
