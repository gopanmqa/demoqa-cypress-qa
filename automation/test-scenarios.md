# DemoQA — Cypress Automation Test Scenarios

## 1. Purpose

This document defines the planned automated test scenarios for the DemoQA web application using Cypress.

The scenarios cover common UI controls, functional workflows, positive and negative testing, and regression coverage.

---

## 2. Automation Scenario Matrix

| Scenario ID | Scenario                                  | Test Type  | Priority | Automation |
| ----------- | ----------------------------------------- | ---------- | -------- | ---------- |
| DQ-AUTO-001 | Verify DemoQA homepage loads successfully | Smoke      | High     | Cypress    |
| DQ-AUTO-002 | Validate Text Box form                    | Functional | High     | Cypress    |
| DQ-AUTO-003 | Validate valid text input                 | Functional | High     | Cypress    |
| DQ-AUTO-004 | Validate invalid email input              | Negative   | Medium   | Cypress    |
| DQ-AUTO-005 | Validate Check Box selection              | Functional | High     | Cypress    |
| DQ-AUTO-006 | Validate Check Box deselection            | Functional | Medium   | Cypress    |
| DQ-AUTO-007 | Validate Radio Button selection           | Functional | High     | Cypress    |
| DQ-AUTO-008 | Validate Web Table data                   | Functional | High     | Cypress    |
| DQ-AUTO-009 | Add a record to Web Table                 | Functional | High     | Cypress    |
| DQ-AUTO-010 | Edit a Web Table record                   | Functional | Medium   | Cypress    |
| DQ-AUTO-011 | Delete a Web Table record                 | Functional | Medium   | Cypress    |
| DQ-AUTO-012 | Validate Button interactions              | Functional | High     | Cypress    |
| DQ-AUTO-013 | Validate Link navigation                  | Functional | Medium   | Cypress    |
| DQ-AUTO-014 | Validate Dynamic Properties               | Functional | Medium   | Cypress    |
| DQ-AUTO-015 | Validate Alert handling                   | Functional | High     | Cypress    |
| DQ-AUTO-016 | Validate Frame interaction                | Functional | Medium   | Cypress    |
| DQ-AUTO-017 | Validate Browser Window behavior          | Functional | Medium   | Cypress    |
| DQ-AUTO-018 | Validate Modal Dialog                     | Functional | Medium   | Cypress    |
| DQ-AUTO-019 | Validate Date Picker                      | Functional | High     | Cypress    |
| DQ-AUTO-020 | Validate Select Menu                      | Functional | High     | Cypress    |

---

## 3. Text Box Scenarios

### DQ-AUTO-002 — Text Box Form

**Objective:** Verify that the Text Box form is available and functional.

**Expected Result:** The required input fields are displayed and accept user interaction.

### DQ-AUTO-003 — Valid Text Input

**Objective:** Submit valid text and contact information.

**Expected Result:** The entered information is processed and displayed correctly.

### DQ-AUTO-004 — Invalid Email

**Objective:** Validate handling of invalid email input.

**Expected Result:** Appropriate validation behavior is displayed.

---

## 4. Check Box Scenarios

### DQ-AUTO-005 — Check Box Selection

**Objective:** Select available checkbox options.

**Expected Result:** Selected options are reflected correctly.

### DQ-AUTO-006 — Check Box Deselection

**Objective:** Deselect previously selected checkbox options.

**Expected Result:** The selected state is removed correctly.

---

## 5. Radio Button Scenarios

### DQ-AUTO-007 — Radio Button Selection

**Objective:** Select an available radio button option.

**Expected Result:** The selected option is correctly identified and mutually exclusive behavior works as expected.

---

## 6. Web Table Scenarios

### DQ-AUTO-008 — Table Data

**Objective:** Validate data displayed in the web table.

**Expected Result:** Table structure and displayed records are available.

### DQ-AUTO-009 — Add Record

**Objective:** Add a new record to the table.

**Expected Result:** The new record appears in the table.

### DQ-AUTO-010 — Edit Record

**Objective:** Modify an existing table record.

**Expected Result:** Updated information is displayed correctly.

### DQ-AUTO-011 — Delete Record

**Objective:** Delete an existing table record.

**Expected Result:** The selected record is removed from the table.

---

## 7. Button Scenarios

### DQ-AUTO-012 — Button Interactions

**Objective:** Validate supported button interactions.

**Expected Result:** Each interaction produces the expected application response.

---

## 8. Link Scenarios

### DQ-AUTO-013 — Link Navigation

**Objective:** Validate available link navigation.

**Expected Result:** The application navigates to the expected destination or displays the expected response.

---

## 9. Dynamic Properties

### DQ-AUTO-014 — Dynamic Elements

**Objective:** Validate elements whose properties or state change dynamically.

**Expected Result:** Cypress correctly identifies and interacts with the elements according to their current state.

---

## 10. Alert Scenarios

### DQ-AUTO-015 — Alert Handling

**Objective:** Validate browser alert and confirmation behavior.

**Expected Result:** The expected alert or confirmation behavior is handled correctly.

---

## 11. Frame Scenarios

### DQ-AUTO-016 — Frame Interaction

**Objective:** Validate interaction with elements inside an iframe.

**Expected Result:** The test can identify and interact with the relevant frame content.

---

## 12. Browser Window Scenarios

### DQ-AUTO-017 — Browser Window

**Objective:** Validate behavior involving additional browser windows or navigation contexts.

**Expected Result:** The expected navigation behavior is validated.

---

## 13. Modal Scenarios

### DQ-AUTO-018 — Modal Dialog

**Objective:** Validate modal dialog behavior.

**Expected Result:** The modal opens, displays the expected content, accepts supported interaction, and can be closed appropriately.

---

## 14. Date Picker

### DQ-AUTO-019 — Date Selection

**Objective:** Validate date-picker functionality.

**Expected Result:** The selected date is displayed correctly and the control behaves as expected.

---

## 15. Select Menu

### DQ-AUTO-020 — Select Option

**Objective:** Validate selection from the available menu options.

**Expected Result:** The selected option is reflected correctly.

---

## 16. Negative Testing

The automation suite should consider:

* Empty required fields
* Invalid email input
* Invalid form data
* Unsupported selections
* Invalid date conditions
* Unexpected UI states
* Invalid interaction sequences

---

## 17. Regression Automation

High-value regression scenarios include:

* Text Box
* Check Box
* Radio Button
* Web Tables
* Buttons
* Links
* Dynamic Properties
* Alerts
* Frames
* Modal Dialogs
* Date Picker
* Select Menu

---

## 18. Automation Design Notes

The Cypress implementation should use:

* Stable selectors
* Reusable commands
* Clear assertions
* Independent test cases
* Fixture-based test data where appropriate
* Appropriate Cypress synchronization
* Clear test naming
* Failure diagnostics

---

## 19. AI-Assisted Testing

AI tools may assist with:

* Test scenario generation
* Cypress test implementation
* Selector analysis
* Test case refinement
* Test data generation
* Failure analysis
* Test coverage review
* Code refactoring

AI-generated output should be reviewed and validated before use.

---

## 20. Project Status

These scenarios represent the planned Cypress automation coverage for the personal DemoQA QA portfolio project.

Executable automation scripts will be added separately when the implementation is available.
