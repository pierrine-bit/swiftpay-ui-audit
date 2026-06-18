# Design Audit Report

## SwiftPay – Send Money Screen

## Executive Summary

This review was conducted to identify usability, accessibility, and interface issues within the SwiftPay "Send Money" screen before implementation. The assessment identified several findings related to readability, user guidance, visual hierarchy, and error prevention. While the overall layout is clear and easy to follow, a number of improvements are required to support a smoother and more accessible user experience. The review was conducted using WCAG 2.2 accessibility guidelines and established usability principles, including Nielsen’s usability heuristics.The findings in this report have been prioritised according to their potential impact on usability, accessibility, and successful task completion.

## Audit Scope

| Item            | Description                   |
| --------------- | ----------------------------- |
| Screen Reviewed | Send Money Screen             |
| Platform        | Mobile Application            |
| Design Tool     | Figma Prototype               |
| Review Type     | UI/UX and Accessibility Audit |


## Findings
| ID | Area | Issue | Principle/Guideline | Severity | Impact | Recommendation |
|------|------|------|------|------|------|------|
| UI-01 | Visual Design | The "Available Balance" text has low contrast against the background. | WCAG 2.2 – Contrast (Minimum) | Critical | Important information may be difficult to read, particularly for users with visual impairments. | Increase contrast to meet WCAG requirements. |
| UX-01 | Visual Hierarchy | The primary action button does not clearly stand out from surrounding content. | Visibility of System Status | High | Users may take longer to identify the next step in the transaction process. | Increase visual emphasis through colour, spacing, or size. |
| UI-02 | Layout | Spacing between form elements is inconsistent across the screen. | Consistency and Standards | Medium | Inconsistent spacing affects readability and visual organisation. | Apply a consistent spacing system throughout the interface. |
| UX-02 | User Guidance | The recipient field does not clearly indicate the expected input. | Recognition Rather Than Recall | High | Users may enter incorrect information or hesitate before proceeding. | Add descriptive labels or helper text. |
| ACC-01 | Readability | Key information is displayed using a small font size. | WCAG – Readable Content | Medium | Smaller text may reduce readability on mobile devices. | Increase font size and strengthen typography hierarchy. |
| UI-03 | Alignment | Some interface elements appear slightly misaligned. | Consistency and Standards | Medium | Misalignment reduces visual consistency and polish. | Align components using a consistent grid structure. |
| UX-03 | Error Prevention | No validation or input guidance is shown during data entry. | Error Prevention | Critical | Users may submit incomplete or incorrect transaction details. | Provide validation messages and input constraints. |
| ACC-02 | Interaction | Touch targets appear smaller than recommended accessibility guidelines. | WCAG 2.5.5 – Target Size | High | Smaller targets increase the likelihood of selection errors. | Ensure interactive elements meet recommended touch-target dimensions. |
## Priority Actions

### Critical

* Improve text contrast for important information.
* Introduce validation and error-prevention mechanisms.

### High

* Improve visibility of the primary action button.
* Provide clearer guidance for transaction inputs.
* Increase touch-target sizes.

### Medium

* Improve typography hierarchy.
* Standardise spacing and alignment.

## Overall Assessment

The screen provides a straightforward structure for completing a money transfer and follows a familiar mobile layout. However, several issues should be addressed before implementation to improve readability, reduce user errors, and support accessibility requirements.

The highest-priority findings relate to accessibility, input guidance, and error prevention, as these areas have the greatest impact on successful task completion.

## Conclusion

The design provides a solid foundation, but refinement is required before development begins. Addressing the findings outlined in this report will improve clarity, accessibility, and overall usability while reducing the likelihood of user errors during the transaction process.
