# SafeTest

A sample frontend testing project built with React and SafeTest.

This repository demonstrates how to set up and run SafeTest for UI and visual testing in a simple React application. It includes the application source, SafeTest configuration, and generated image snapshots used for visual comparison.

## Overview

The project uses a React app as the system under test and shows a basic SafeTest workflow for validating UI behavior and visual output.

## Tech Stack

| Tool | Purpose |
|------|---------|
| React | Frontend application |
| SafeTest | UI / visual testing |
| JavaScript | Application logic |
| TypeScript | SafeTest setup |
| HTML / CSS | UI structure and styling |

## Project Structure

```text
SafeTest/
├── __image_snapshots__/           # Stored image snapshots for visual assertions
├── public/                        # Public static assets
├── src/                           # Application source code
├── .gitignore                     # Git ignore rules
├── README.md                      # Project documentation
├── package.json                   # Project metadata and scripts
├── package-lock.json              # Locked dependency versions
└── setup-safetest.tsx             # SafeTest setup/configuration
```

## Getting Started

### Install dependencies

```bash
npm install
```

### Start the application

```bash
npm start
```

### Run SafeTest

```bash
npm run safetest
```

## Notes

- `setup-safetest.tsx` contains the SafeTest configuration for the project.
- `__image_snapshots__/` stores the baseline or generated snapshot images used in visual checks.
- `src/` contains the components and application logic under test.

## Use Case

This project is useful as a small reference implementation for:
- learning SafeTest basics,
- testing React UI components,
- and understanding visual snapshot-based testing in a frontend workflow.

## Author

**Berk Acar**  
[GitHub Profile](https://github.com/brkacar)
