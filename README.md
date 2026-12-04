# MPHY0058 · Signal and Image Processing

This project estimates pulse rate from two recordings: an optical sensor trace (Part A) and a fingertip video (Part B).

## Coursework files

- [Combined notebook](MPHY0058_group_coursework.ipynb) — analysis for Parts A and B.
- [Final report](team%20coursework%20report%20final%20version.docx) — methods, results, figures and discussion. Download the file to read it in Word.

## [Supporting files](supporting/)

The individual notebooks cover the [optical signal](supporting/Part_A.ipynb), [video grayscale extraction](supporting/task_b_video_grayscale.ipynb) and [video pulse-rate estimation](supporting/PartB_FFT_heart_rate.ipynb). The [report draft](supporting/team%20coursework%20report%20draft.docx) is an earlier version.

The individual notebooks use paths relative to the repository root. If your Jupyter kernel starts in [`supporting/`](supporting/), run `%cd ..` before executing their cells.

Project data are in [data/](data/), with plots and processing outputs in [figures/](figures/) and [outputs/](outputs/).

The original fingertip video is stored with Git LFS. After cloning, run `git lfs pull` from the repository root to download `data/video_of_finger.MOV` before running the video extraction cells.

## AI declaration

OpenAI Codex (`gpt-6.1-sol`) was used to generate and debug the video-extraction code, run validation checks and draft the explanation of that step in the notebook. OpenAI Codex (`gpt-6.2-sol`) assisted with drafting and revising the report, finding references, editing the discussion of contact pressure and ECG validation, and inserting a figure. OpenAI Codex also helped organise the repository and write this README.
