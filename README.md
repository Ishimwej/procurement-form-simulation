# Procurement Form Error Simulation
## Author 
Daniel Irenge Bashimbe
## Overview
This project is a **JavaScript simulation of a procurement form** that demonstrates error detection and validation.  
It validates multiple procurement forms, highlights errors, and calculates the total cost for valid forms.  
The terminal output is **styled using Chalk**, making it easy to read and professional.

---

## Features
- Simulates multiple procurement forms stored in an array
- Validates each form for:
  - Missing item name
  - Quantity ≤ 0
  - Negative or zero unit price
  - Invalid supplier email
  - Approval not given
- Logs errors in **red**, warnings in **yellow**, and valid form success in **green**
- Calculates total cost for valid forms
- Loops through all forms and displays results in a **clear, styled terminal output**

---

## Files in the Project
- `procurementFormSimulation.js` — Main program file with validation logic
- `package.json` — Project metadata and dependencies
- `package-lock.json` — Automatically generated lock file for dependencies
- `node_modules/` — Contains the installed Chalk library (optional to include)
- `README.md` — This file, explaining the project

---

## Installation
1. Make sure [Node.js](https://nodejs.org/) is installed.
2. Open the terminal in the project folder.
3. Install dependencies:

```bash
npm install chalk@4
