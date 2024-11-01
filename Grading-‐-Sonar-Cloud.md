# SonarCloud Metrics Breakdown and Scoring Criteria

## 1. Code Coverage – 20 Points
**Definition**: Measures the percentage of code that is covered by unit tests. A higher percentage indicates more reliable code.

| Code Coverage (%) | Points Awarded |
|-------------------|----------------|
| 90% - 100%        | 20             |
| 80% - 89%         | 17             |
| 70% - 79%         | 14             |
| 60% - 69%         | 10             |
| Below 60%         | 5              |

## 2. Bugs – 15 Points
**Definition**: Identifies defects in the code that could result in incorrect behavior. Fewer bugs indicate a higher score.

| Number of Bugs    | Points Awarded |
|-------------------|----------------|
| 0 - 1             | 15             |
| 2 - 3             | 12             |
| 4 - 6             | 9              |
| 7 - 10            | 5              |
| More than 10      | 2              |

## 3. Vulnerabilities – 15 Points
**Definition**: Identifies security risks in the code. Fewer vulnerabilities result in a higher score.

| Number of Vulnerabilities | Points Awarded |
|---------------------------|----------------|
| 0                         | 15             |
| 1                         | 12             |
| 2 - 3                     | 9              |
| 4 - 5                     | 5              |
| More than 5               | 2              |

## 4. Code Smells – 20 Points
**Definition**: Flags pieces of code that may indicate deeper problems with maintainability. Fewer code smells improve the score.

| Number of Code Smells | Points Awarded |
|-----------------------|----------------|
| 0 - 10                | 20             |
| 11 - 25               | 15             |
| 26 - 50               | 10             |
| 51 - 100              | 5              |
| More than 100         | 2              |

## 5. Technical Debt – 20 Points
**Definition**: Measures the amount of work required to fix maintainability issues. Lower technical debt results in a higher score.

| Technical Debt (Hours) | Points Awarded |
|------------------------|----------------|
| 0 - 5                  | 20             |
| 6 - 15                 | 15             |
| 16 - 30                | 10             |
| 31 - 50                | 5              |
| More than 50           | 2              |

## 6. Code Complexity – 10 Points
**Definition**: Measures the complexity of code, such as deeply nested loops or large methods. Lower complexity results in better scores.

| Complexity Score       | Points Awarded |
|------------------------|----------------|
| Excellent (0 - 50)     | 10             |
| Good (51 - 100)        | 8              |
| Average (101 - 200)    | 6              |
| Poor (201 - 300)       | 4              |
| Very Poor (>300)       | 2              |

## Total Scoring Breakdown

| Metric          | Max Points |
|-----------------|------------|
| Code Coverage   | 20         |
| Bugs            | 15         |
| Vulnerabilities | 15         |
| Code Smells     | 20         |
| Technical Debt  | 20         |
| Code Complexity | 10         |
| **Total**       | **100 Points** |
