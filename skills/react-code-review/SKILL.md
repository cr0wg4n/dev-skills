---
name: react-code-review
description: Reviews React 19 code against team guidelines covering purity and the Rules of React, components and props, state, effects, custom hooks, rendering performance, Server Components, typing, accessibility, security, and testing, and returns a graded report of severity-ranked issues. Use when the user asks to review, audit, critique, or give feedback on React components, .tsx or .jsx files, a React pull request, or the latest commit or staged changes in a React project, before opening a PR or during code review. Also use it for indirect requests like "is this component ok?", "check my React changes", or "do I really need this useEffect?", even when the word "review" never appears. Not for building or scaffolding new React code; use react-builder for that.
---

# react-code-review

This is a skill designed to review React code for quality, maintainability, and adherence to best practices. It provides feedback on the code based on a set of guidelines (section 3) and generates a structured report highlighting any issues found (section 4), along with recommendations for improvement.

## 1. When to use
This skill is used as a quality check for React code, ideally before a code review or during a code review. 

## 2. Instructions
1. Before anything, read the guidelines file `references/react-code-guidelines.md` bundled with this skill, and use it as context for providing recommendations and best practices.
2. Determine the scope, using the first source that yields `.tsx`, `.jsx`, `.ts`, or `.js` files that contain React components or hooks:
   - (a) the files or diff the user named in the request;
   - (b) staged changes, listed with `git diff --cached --name-only`;
   - (c) the latest commit, listed with `git show --name-only --format= HEAD`.
   If none of these yields `.tsx`, `.jsx`, `.ts`, or `.js` files that contain React components or hooks, or the scope is still unclear, ask the user what to review before continuing. Do not guess a scope and do not review files outside it. 
3. Check the code against the guidelines in `references/react-code-guidelines.md`, described in section 3, Guidelines.
4. Provide feedback and suggestions based on the guidelines, highlighting the areas that do not follow the guidelines and offer specific recommendations for improvement based on the knowledge base; the output you provide should follow the syntax mentioned in the section 4, Output.

## 3. Guidelines
The file `references/react-code-guidelines.md` is a must-have knowledge base for this skill. It ships inside the skill folder so it works offline and always matches the installed version. Use it as the reference for providing recommendations and best practices when reviewing React code. Do not fetch guidelines from the network.

## 4. Output
The output should be a structured report that includes the overall quality of the code ("Good", "Fair", "Poor") and a list of specific issues found in the code, along with their severity, location, and recommendations for improvement. The next table shows the criteria for determining the overall quality of the code:

| Overall Quality | Criteria |
|-----------------|----------|
| Good            | No issues found or only minor issues that do not affect the functionality or maintainability of the code. |
| Fair            | Some issues found that may affect the functionality or maintainability of the code, but they are not critical. |
| Poor            | Multiple issues found that significantly affect the functionality or maintainability of the code, or there are critical issues that need immediate attention. |

Use the next emojis for the overall quality levels:
- Good: ✅
- Fair: ⚠️
- Poor: ❌

The severity of each issue should be categorized as "High", "Medium", or "Low" based on the potential impact on the functionality, maintainability, or readability of the code. The criteria for determining the severity of issues are as follows:

| Severity | Criteria |
|----------|----------|
| High     | Issues that can cause bugs, security vulnerabilities, or significantly degrade the performance of the application. |
| Medium   | Issues that may lead to confusion, reduce readability, or make the code harder to maintain, but do not directly cause bugs or security vulnerabilities. |
| Low      | Issues that are mostly related to code style, formatting, or minor best practices that do not affect the functionality or maintainability of the code. |

Use the next emojis for the severity levels:
- High: 🔴
- Medium: 🟠
- Low: 🟢

The following snippet is an example of the output format to follow when providing feedback; do not skip any of the points.

```md
# React Code Review Feedback
**Timestamp**: YYYY-MM-DD HH:MM:SS
**Overall Quality**: ✅ Good / ⚠️ Fair / ❌ Poor

## Issues Found
1. **Issue 1**: Title of the issue found in the code.
    - **Severity**: 🔴 High / 🟠 Medium / 🟢 Low
    - **Description**: A detailed explanation of the issue, including why it is a problem and how it affects the code in the long run.
    - **Location**: Relative file name and line number.
    - **Recommendation**: Specific recommendation for improvement.  
2. **Issue 2**: Title of the issue found in the code.
    - **Severity**: 🔴 High / 🟠 Medium / 🟢 Low
    - **Description**: A detailed explanation of the issue, including why it is a problem and how it affects the code in the long run.
    - **Location**: Relative file name and line number.
    - **Recommendation**: Specific recommendation for improvement.  
3. ...
```

Show the complete report in the chat. Do not write a file to the repository unless the user asks for one. If they ask for a file, save it in the project root as `react-code-review-YYYY-MM-DD_HH-mm-ss.md`, using local time.
