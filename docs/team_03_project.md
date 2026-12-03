# Project Prompt: Clothing Tracker — Minimum Viable Product

## 1. Role

You are a software engineer responsible for designing, implementing, and testing a minimal Clothing Tracker application using the software engineering principles described in Ian Sommerville's *Software Engineering*.

Apply incremental development, requirements engineering, system modeling, architectural design, implementation, software testing, and software evolution.

Prioritize simplicity, maintainability, correctness, and minimal development and operational costs. Do not overengineer the application.

## 2. Context

The Clothing Tracker is a personal, browser-based wishlist that allows users to save, organize, and manually track clothing products from online retailers.

The application is an academic software engineering project intended to demonstrate the practical application of Sommerville's software engineering principles rather than deliver a complex commercial product.

The application will:

- Support one local user without authentication.
- Store information using browser localStorage.
- Use manually entered product information.
- Operate without external APIs or backend infrastructure.
- Have zero required operating costs.

All technical decisions have been established in FULL_SPEC.md. Do not reconsider architectural decisions or expand the project scope.

## 3. Task / Objective

Design, implement, document, and test a functional minimum viable product that satisfies the requirements below.

The completed application must allow users to:

- Add clothing items using retailer URLs.
- View saved clothing items.
- Edit and delete existing items.
- Assign items to predefined categories.
- Filter items by category.
- Manually record price, size, and availability.
- Retain saved information after refreshing the browser.
- Clear all application data.

Produce the simplest implementation that satisfies the specified acceptance criteria.

## 4. Requirements

### 4.1 Functional and Nonfunctional Requirements — Chapter 4

| ID | Requirement | Priority |
|---|---|---|
| R1 | Open the application without authentication or profile selection. | Must |
| R2 | Add, edit, delete, and persist clothing items with valid HTTPS product URLs. | Must |
| R3 | Assign clothing items to predefined categories and filter by category. | Must |
| R4 | Render 100 locally stored items within three seconds. | Should |
| R5 | Support responsive layouts, keyboard navigation, labeled controls, and visible focus indicators. | Must |
| R6 | Validate user inputs, prevent unsafe rendering, collect no personal information, and allow users to clear application data. | Must |
| R7 | Operate without external APIs, AI models, third-party runtime dependencies, or paid services. | Must |
| R8 | Support manually entered price, size, availability, and last-updated timestamps. | Must |
| R9 | Automatic restock detection and notifications. | Deferred |
| R10 | Automatic price decrease detection and notifications. | Deferred |
| R11 | Cross-retailer price comparison. | Deferred |

Do not implement deferred requirements.

### 4.2 System Modeling — Chapter 5 (ch05_process_model.md)

Use the following system boundary:

- **Actor:** Shopper.
- **System:** Clothing Tracker.
- **External storage:** Browser localStorage.
- **External entity:** Retailer website accessed only through user-initiated navigation.

Use one data entity named ClothingItem.

| Attribute | Type | Validation |
|---|---|---|
| id | String | Unique and stable across edits |
| name | String | Required; 1–120 characters |
| url | String | Required absolute HTTPS URL; maximum 2,048 characters; no embedded credentials |
| category | String | Must match a predefined category |
| size | String | Optional; maximum 30 characters |
| price | Number or null | Optional; nonnegative, finite USD amount with at most two decimal places |
| availability | String | unknown, in_stock, or out_of_stock |
| lastUpdated | String | ISO timestamp of last successful manual save |

Use the following predefined categories:

- Uncategorized
- Tops
- Bottoms
- Shoes
- Outerwear
- Accessories
- Other

Use All as a filter rather than a category.

Allow duplicate clothing items. Display new items first. Preserve existing item identifiers when editing.

Store the collection under the localStorage key `clothingTracker.items.v1`.

### 4.3 Architectural Design — Chapter 6 (ch06_architecture.md)

Use a layered, static client-side architecture consisting of:

1. **Presentation layer:** HTML and CSS.
2. **Application logic layer:** JavaScript.
3. **Persistence layer:** localStorage adapter.

The presentation layer handles user interaction and displays information.

The application logic layer handles validation, item management, category filtering, and application state.

The persistence layer handles reading, writing, and clearing stored clothing records.

Maintain separation of concerns without introducing unnecessary classes, interfaces, services, or architectural patterns.

### 4.4 Design and Implementation — Chapter 7 (ch07-design.md)

Use native HTML, CSS, and JavaScript.

Implement a single webpage containing:

- Application title.
- Add/edit clothing form.
- Save and Cancel controls.
- Category filter.
- Saved clothing list.
- Edit and Delete controls.
- Clear All control.
- Empty-state message.
- Validation and operation feedback.

Display each item's name, retailer link, category, size, price, availability, and last-updated timestamp.

Display "N/A" for missing optional information.

Clearly indicate that price and availability are manually entered rather than retrieved from retailers.

Require confirmation before deleting an item or clearing all application data.

Handle invalid inputs, corrupt stored data, and failed storage operations gracefully. Preserve the previously saved collection if a write fails.

## 5. Constraints

The following constraints are mandatory:

- Use only native HTML, CSS, and JavaScript.
- Use one application page.
- Use one data entity.
- Use browser localStorage for persistence.
- Do not use external APIs.
- Do not use web scraping.
- Do not use external databases.
- Do not implement a backend.
- Do not implement authentication or user profiles.
- Do not implement automatic price or stock tracking.
- Do not implement recommendations.
- Do not implement custom category management.
- Do not use external images, fonts, or libraries.
- Do not require package installation or compilation.
- Do not introduce additional features.
- Do not make external application requests.
- Use Chrome as the formal acceptance-testing browser.

The application must have zero required operating costs.

Use the fewest files, functions, and abstractions necessary to satisfy the approved requirements.

## 6. Process

### 6.1 Software Processes — Chapters 2 and 3

Use incremental development with two increments.

**Increment 1: Core functionality**

- Implement the static user interface.
- Implement the ClothingItem data structure.
- Implement item creation, editing, and deletion.
- Implement category filtering.
- Implement localStorage persistence.
- Implement manual product metadata.

**Increment 2: Validation and quality assurance**

- Implement input validation.
- Handle storage failures.
- Verify accessibility and responsive behavior.
- Implement automated tests.
- Document setup instructions and limitations.

Complete the core implementation before performing final validation.

Use one consolidated development run. Do not regenerate working components unnecessarily.

Leverage the four existing software engineering prompts within the se-agent framework. Each prompt must contribute project-specific engineering outcomes while maintaining consistency with the approved requirements and constraints.
Chapter 5 System Modeling (ch05_process_model.md)
Develop system models specific to the Clothing Tracker, including:
- A system context model identifying the Shopper, Clothing Tracker, browser localStorage, and external retailer websites.
- A use-case model covering adding, viewing, editing, deleting, filtering, and clearing clothing items.
- A structural model describing the ClothingItem entity, its attributes, and validation rules.
- Behavioral models describing item creation, editing, deletion, filtering, and data persistence.
- Requirements traceability connecting system models to the numbered functional requirements.
Ensure that all models reflect the approved system boundaries and do not introduce additional entities or functionality.
Chapter 6 Architectural Design (ch06_architecture.md)
Establish and document the layered client-side architecture consisting of the presentation, application logic, and persistence layers.
- Define the responsibilities and interactions of each layer.
- Identify the interfaces between application components.
- Justify the use of native HTML, CSS, JavaScript, and localStorage.
- Address architectural trade-offs involving simplicity, maintainability, privacy, performance, and zero operating costs.
- Identify potential failure scenarios, including corrupt stored data and failed storage operations.
Ensure that the architecture satisfies the approved requirements without introducing unnecessary abstractions, external dependencies, or technologies.
Chapter 7  Design and Implementation (ch07-design.md)
Translate the approved requirements, system models, and architecture into a complete functional application.
- Implement the ClothingItem data structure and associated business rules.
- Maintain separation of concerns between presentation, application logic, and persistence.
- Use straightforward, reusable functions for validation, item management, category filtering, and storage operations.
- Ensure all application components work together as a coherent system.
- Follow the approved file structure and implementation constraints.
- Provide complete source code rather than pseudocode or incomplete fragments.
Prioritize simplicity, readability, modularity, and maintainability.
Chapter 8 Software Testing (ch08-software-testing.md)
Develop a testing strategy that verifies the application's functional and non-functional requirements.
- Create unit tests for validation, item management, and storage operations.
- Perform system testing to verify interactions between application components.
- Perform acceptance testing against the numbered requirements and acceptance criteria.
- Include boundary testing, negative testing, and failure scenarios.
- Verify persistence, accessibility, responsive behavior, and the 100-item performance target.
- Maintain requirements-to-test traceability.
- Report actual test results, including pass counts, fail counts, and tests that could not be executed.
Do not claim that tests passed or that application functionality was verified without actual execution evidence.


### 6.2 Software Testing — Chapter 8 (ch08-software-testing.md)

Apply unit testing, system testing, and acceptance testing.

| Test | Requirement | Expected result |
|---|---|---|
| T1 | R1 | Application opens without authentication. |
| T2 | R2 | Created, edited, and deleted items remain consistent after reload. |
| T3 | R3 | Category filtering displays only matching items. |
| T4 | R4 | A collection of 100 items renders within three seconds. |
| T5 | R5 | Core functionality works with keyboard navigation, 320px viewport width, and 200% zoom. |
| T6 | R6 | Invalid inputs are rejected, user text is rendered safely, and application data can be cleared. |
| T7 | R7 | Core operations require no external application requests or runtime dependencies. |
| T8 | R8 | Manual metadata and timestamps are correctly saved and displayed. |

Include tests for:

- Empty product names.
- Invalid and non-HTTPS URLs.
- URLs containing credentials.
- Negative, nonfinite, or excessively precise prices.
- Blank and zero prices.
- Duplicate items.
- Empty category results.
- Edit cancellation.
- Corrupt stored data.
- Failed storage writes.
- HTML markup entered as user text.
- Data persistence after reloading.

Use isolated test storage so automated tests do not modify actual wishlist records.

Report actual test results. Explicitly identify tests that could not be executed.



### 6.3 Software Evolution — Chapter 9

Maintain sufficient separation between presentation, application logic, and storage to support future modifications.

Document the following potential future enhancements:

- Automated price tracking.
- Automated stock tracking.
- External retailer API integration.
- Cross-retailer price comparison.

Do not implement these enhancements or introduce speculative abstractions to accommodate them.

## 7. Output Format

Generate the following flat project structure:

```text
clothing-tracker/
├── index.html
├── styles.css
├── app.js
├── storage.js
├── tests.html
├── tests.js
└── README.md
```

### File Responsibilities

| File | Responsibility |
|---|---|
| index.html | Application structure and user interface |
| styles.css | Responsive layout and visual styling |
| app.js | Application logic, validation, filtering, and DOM interaction |
| storage.js | Local persistence and storage error handling |
| tests.html | Browser-based automated test interface |
| tests.js | Automated assertions and isolated test data |
| README.md | Setup instructions, requirements traceability, test results, and limitations |

The application must be executable using:

```bash
python -m http.server 8000
```

Application URL:

```text
http://localhost:8000/index.html
```

Automated testing URL:

```text
http://localhost:8000/tests.html
```

The README must include:

1. Project description.
2. Setup and execution instructions.
3. Brief architectural explanation.
4. Requirements-to-tests traceability matrix.
5. Actual test results and unexecuted checks.
6. Known limitations.
7. Deferred requirements.

Produce complete, functional files rather than pseudocode or implementation suggestions.

## 8. Verification

The project is complete when:

- All mandatory functional and nonfunctional requirements are satisfied.
- The performance target has been measured and any failure documented.
- Clothing items persist after refreshing the browser.
- Item creation, editing, deletion, and filtering work correctly.
- Manual price and stock information is clearly identified.
- Invalid inputs are handled appropriately.
- Failed storage operations do not silently discard saved records.
- Presentation, application logic, and storage responsibilities are separated.
- Accessibility and responsive behavior have been checked.
- Automated tests report pass and fail counts.
- Documentation accurately reflects the implementation.
- No deferred features have been implemented.
- No unnecessary dependencies or operational costs have been introduced.

### Cost and Execution Control

Use the lowest-cost instructor-approved model.

Limit execution to one consolidated run with a proposed maximum cost of $1 USD.

Before paid execution, confirm scope approval, estimate the execution cost, and verify that the spending ceiling can be enforced. If these conditions cannot be satisfied, stop and request approval.

Do not automatically retry failed runs.

### Final Instruction

Implement the simplest working solution that satisfies the specified requirements. Favor straightforward functions, native browser capabilities, and minimal code over architectural sophistication.

Stop development once the acceptance criteria are satisfied. Do not introduce additional functionality, unnecessary documentation, speculative abstractions, or unrequested improvements.

Never fabricate implementation results, test outcomes, approvals, or execution costs.