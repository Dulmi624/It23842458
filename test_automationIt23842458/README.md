# Transliteration Accuracy Testing Automation

## BSc (Hons) in Information Technology – Year 3
**Assignment 1 – IT3040 ITPM Semester 1**  
**Student:** Dulmi Madushika  
**Registration Number:** IT23842458

---

## Project Overview
This project automates the testing of the Chat Sinhala transliteration function at [PixelsSuite Chat Translator](https://www.pixelssuite.com/chat-translator). The goal is to evaluate how accurately the application converts chat-style Singlish input into Sinhala output, focusing on informal Sinhala typing scenarios.

## Assignment Objective
- Identify 50 test cases where the system fails to correctly convert chat-style Singlish into Sinhala (at least 2 for each of the 24 input types).
- Automate all scenarios using Playwright.
- Record execution results in the provided Excel file ("Assignment 1 - Test cases").

## Repository Structure
- All Playwright scripts and configuration files are included.
- The completed Excel file with test results is provided.
- This README contains setup and usage instructions.

## Prerequisites
- [Node.js](https://nodejs.org/) (v16 or above)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- Internet connection (for accessing the test site)


## Running the Tests
1. Ensure all dependencies are installed.
2. Run the Playwright tests:
   ```sh
   npx playwright test
   ```
3. Test results will be displayed in the terminal and can be viewed in the Playwright report:
   ```sh
   npx playwright show-report
   ```

