# UX Principles Applied

## SwiftPay – Send Money Screen

## Overview

This review evaluates the SwiftPay "Send Money" screen using established usability principles. The objective was to assess how effectively the design supports users in completing a transaction and identify areas where the experience could be improved. The findings below focus on the principles most relevant to the issues identified during the audit.


## Visibility of System Status

### Observation

The design does not show how users will be informed when information is missing, invalid, or successfully submitted. The disabled "Send Money" button also provides no indication of why the action is unavailable.

### Impact

Without feedback, users may be unsure about the current state of the transaction or what action is required next.

### Recommendation

Provide inline validation, status messages, and confirmation feedback to keep users informed throughout the process.

## Error Prevention

### Observation

No validation rules or input constraints are visible during data entry.

### Impact

Users may enter incomplete or incorrect information without receiving immediate guidance.

### Recommendation

Introduce field validation, input restrictions, and confirmation checks before submission.


## Recognition Rather Than Recall

### Observation

The recipient field provides limited guidance regarding the information expected.

### Impact

Users must rely on their own interpretation rather than being guided by the interface.

### Recommendation

Use descriptive labels, examples, and helper text to clarify expected input.

## User Control and Freedom

### Observation

The design does not clearly indicate whether users can review or edit transaction details before completing the transfer.

### Impact

Users may feel uncertain when submitting information without an opportunity to verify it.

### Recommendation

Provide a review step or confirmation screen before the transaction is finalised.

## Visual Hierarchy

### Observation

The primary action button competes visually with surrounding content and does not immediately draw attention.

### Impact

Users may take longer to identify the next action required to complete the transaction.

### Recommendation

Strengthen the visual prominence of the primary action through spacing, contrast, and emphasis.

## Consistency and Standards

### Observation

Some inconsistencies are visible in spacing, alignment, and visual grouping across the interface.

### Impact

These inconsistencies affect the overall polish of the design and can make the interface harder to scan.

### Recommendation

Apply a consistent design system for spacing, alignment, and component placement.

## Affordance

### Observation

Certain interactive elements provide limited visual indication that they can be selected or edited.

### Impact

Users may overlook available actions or hesitate before interacting with them.

### Recommendation

Use clearer button styling, visual states, and interaction cues to improve discoverability.

## Feedback

### Observation

The design does not demonstrate how users will be notified when actions are successful or when errors occur.

### Impact

Users may be uncertain whether an action has been completed or requires further attention.

### Recommendation

Provide success messages, validation feedback, and transaction confirmations.

## UX Priorities

### High Priority

* Introduce validation and feedback mechanisms.
* Improve guidance for form inputs.
* Strengthen the visibility of the primary action.

### Medium Priority

* Improve consistency across interface elements.
* Provide clearer affordances for interactive controls.
* Add review and confirmation steps.

## Overall Assessment

The transaction flow is simple and easy to follow, which helps users focus on the task. However, the design relies heavily on user assumptions in areas such as validation, feedback, and input guidance.

Most of the identified issues can be addressed through small design improvements that reduce uncertainty and make the transaction process more intuitive.

## Conclusion

The review identified opportunities to strengthen feedback, guidance, and error prevention throughout the transaction flow. Addressing these areas will improve usability, reduce avoidable mistakes, and create a smoother experience for users completing money transfers.
