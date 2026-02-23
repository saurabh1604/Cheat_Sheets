# The Numerical Combat Sheet

This repository contains the source code for a comprehensive cheat sheet covering Modules 3-6 of your numerical analysis/statistics course.

## Files

*   `cheat_sheet.tex`: The LaTeX source code for the cheat sheet.

## How to Compile

### Option 1: Overleaf (Recommended)

1.  Go to [Overleaf](https://www.overleaf.com/).
2.  Create a "New Project" -> "Blank Project".
3.  Open `main.tex` (or whatever the default file is).
4.  Delete all the content in the editor.
5.  Copy the entire content of `cheat_sheet.tex` from this repository.
6.  Paste it into the Overleaf editor.
7.  Click "Recompile".
8.  Download the PDF!

### Option 2: Local LaTeX Installation

If you have a LaTeX distribution installed (e.g., TeX Live, MiKTeX, MacTeX):

1.  Open your terminal or command prompt.
2.  Navigate to the directory containing `cheat_sheet.tex`.
3.  Run the following command:
    ```bash
    pdflatex cheat_sheet.tex
    ```
4.  This will generate `cheat_sheet.pdf`.

## Topics Covered

*   **Module 3:** t-tests (One-sample, Independent, Paired), Chi-Square Tests.
*   **Module 4:** Hypothesis Testing Workflow, Proportions (z-test), ANOVA, Confidence Intervals.
*   **Module 5:** Correlation, Simple Linear Regression, Simple Exponential Smoothing (SES).
*   **Module 6:** Holt’s Method, Moving Averages, Gaussian Mixture Models (GMM), EM Algorithm, White Noise Tests.

Enjoy your studies and good luck!
