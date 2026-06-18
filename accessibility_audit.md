# Accessibility Audit

## SwiftPay – Send Money Screen

## Overview

This review focuses on the accessibility of the SwiftPay "Send Money" screen. The objective was to identify design decisions that may create barriers for users and assess them against relevant WCAG 2.2 guidelines.

The assessment focused on readability, interaction, form usability, and accessibility support for users with visual, motor, and cognitive impairments.

## Finding 1: Low Contrast for Balance Information

### Observation

The "Available Balance" text uses a light gray colour against a white background.

### Impact

The information may be difficult to read for users with low vision or reduced contrast sensitivity. Since balance information is important for decision-making, poor readability increases the risk of mistakes during a transaction.

### WCAG Reference

**1.4.3 – Contrast (Minimum)**

### Severity

**Critical**

### Recommendation

Increase the contrast ratio between the text and background to meet WCAG AA requirements.

## Finding 2: Small Text Used for Important Information

### Observation

Some key information is displayed using a relatively small font size compared to the rest of the interface.

### Impact

Smaller text requires more effort to read, particularly on mobile devices or in environments with poor lighting conditions.

### WCAG Reference

**Perceivable Information and User Interface Components**

### Severity

**Medium**

### Recommendation

Use a larger font size for important content and maintain a clear typography hierarchy throughout the screen.


## Finding 3: Small Touch Targets

### Observation

Some interactive elements appear smaller than the recommended minimum touch-target size.

### Impact

Users may have difficulty selecting the correct control, particularly when using the application on smaller screens or when operating the device with one hand.

### WCAG Reference

**2.5.5 – Target Size**

### Severity

**High**

### Recommendation

Ensure all interactive elements meet the recommended minimum touch-target size of 44 × 44 pixels.

## Finding 4: Limited Input Guidance

### Observation

Input fields provide little information about the expected format or type of data required.

### Impact

Users may hesitate when completing the form or enter incorrect information.

### WCAG Reference

**3.3.2 – Labels or Instructions**

### Severity

**High**

### Recommendation

Provide clear labels, helper text, or examples to guide users when entering information.

## Finding 5: No Visible Error Identification

### Observation

The design does not show how validation errors will be communicated to users.

### Impact

Users may not understand why a transaction cannot proceed or what needs to be corrected.

### WCAG Reference

**3.3.1 – Error Identification**

### Severity

**Critical**

### Recommendation

Provide clear validation messages that explain the problem and how it can be resolved.

## Finding 6: Missing Focus States

### Observation

No visible focus indicators are shown for interactive elements.

### Impact

Users navigating with a keyboard or assistive technology may have difficulty identifying their current position on the screen.

### WCAG Reference

**2.4.7 – Focus Visible**

### Severity

**Medium**

### Recommendation

Introduce visible focus states for all interactive controls.

## Accessibility Priorities

### Critical

* Improve contrast for balance information.
* Provide clear error identification and validation feedback.

### High

* Improve input guidance.
* Increase touch-target sizes.

### Medium

* Improve text readability.
* Add visible focus indicators.

## Overall Assessment

The design follows a clean and simple layout, but several accessibility considerations should be addressed before implementation. The most significant issues relate to contrast, validation feedback, and input guidance, as these directly affect a user's ability to complete a transaction successfully.

Addressing these findings will improve accessibility, support WCAG 2.2 compliance, and create a more inclusive experience for a wider range of users.

## Conclusion

The review identified a number of accessibility issues that can be resolved through relatively small design changes. Prioritising contrast, validation feedback, and input guidance will have the greatest impact on improving accessibility and usability across the interface.
