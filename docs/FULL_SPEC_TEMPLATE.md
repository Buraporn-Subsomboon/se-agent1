# Full Spec: Clothing Tracker

**Team:** Kendall Atkins, Maimuna, Buraporn, Kendall Van Beveren  **Date:** 2026-11-19  **Committer:** Buraporn Subsomboon : confirm designated committer

**Roles:** Product Owner Kendall Atkins | Process lead Maimuna | Architect Buraporn | Quality lead Kendall Van Beveren | Prompt engineer Maimuna

---

## 0. The idea (Chapter 1)

- **Single main problem and user:** People who browse clothing online need one browser-accessible place to save clothing links, organize items, and review price and availability information without repeatedly visiting each retailer.
- **Who is harmed if the app fails, is wrong, or leaks data?** Users could lose saved wishlists, rely on outdated or incorrect prices or stock status, or have browsing preferences exposed to someone using the same browser or device. Retailers could be affected by excessive automated requests if price retrieval is implemented irresponsibly.
- **What the app must never do:** Store personally identifiable information (per brief); represent unverified prices as live; claim that local-only profiles provide secure online authentication; transmit wishlist data without disclosure; bypass retailer access restrictions or terms.
- **AI contribution:** AI translated the brief into a problem statement and identified risks; no new capabilities were treated as confirmed requirements.

## 1. Process and plan (Chapters 2 and 3)  Owner: Maimuna

- **Proposed process model:** Incremental development will be used because the application can be divided into manageable components, including local wishlist management, category organization, external product retrieval, and price and stock tracking. Each increment shall have measurable acceptance criteria and corresponding tests.
- **Proposed practices (confirm with team):** The team will use a shared task board, regular progress meetings, individual module ownership, peer review, and requirements-to-test traceability. Engineering decisions shall be reviewed by the team before being incorporated into the final project prompt.
- **Definition of Done (proposed):**
- [ ] All mandatory requirements are implemented and satisfy their acceptance criteria.
- [ ] Business logic is separated from presentation code.
- [ ] Application-specific tests are implemented and executed.
- [ ] Core functionality is usable on desktop and mobile browser viewports.
- [ ] Saved clothing information persists after reloading.
- [ ] Price and stock changes are correctly detected for supported products.
- [ ] External API failures are handled without losing saved information.
- [ ] No PII, passwords, or credentials are collected or stored.
- [ ] External data sources have been approved.
- [ ] Source code, architecture, and testing instructions are documented.
- [ ] Changes are reviewed by the team, and actual test results are recorded.

- **Sprint plan (proposed):**

| Sprint | Objective | Expected outcome |
| 1 | Core functionality | Local profile entry, navigation, wishlist management, input validation, and local persistence. |
| 2 | Organization and usability | Category management, MyClothes functionality, responsive layouts, and accessibility. |
| 3 | Price and stock integration | Approved API integration, variant-specific price and stock tracking, notifications, error handling, and integration testing. |

The sprint plan represents the logical development increments. For the final project, the team shall consolidate the approved requirements into one structured Markdown prompt for instructor-managed se-agent execution.

### Biggest schedule risk
The primary schedule risk is obtaining approval to use the external product data provider and ensuring reliable integration.

Four browser-based proof-of-concept experiments have demonstrated the technical feasibility of product search, individual product retrieval, variant-specific pricing and availability, and change detection.

The team shall obtain provider permission and instructor approval before integrating the external API. If integration is unavailable or not approved, the team shall establish an alternative scope with the instructor.

### AI and Individual Contributions
AI assisted in proposing the incremental development process, sprint organization, risk mitigation strategies, and feasibility experiments.

The Architect independently conducted four browser-based experiments to evaluate product retrieval and price and stock change detection. The team shall review these findings, confirm the development plan, assign responsibilities, and document individual engineering decisions before submitting the final project prompt.

## 2. Requirements (Chapter 4)  Owner (Product Owner): Kendall Atkins

### Stakeholders and what each wants

| Stakeholder | Wants |
|---|---|
| Clothing shopper / wishlist owner | Save, organize, and track clothing items without repeatedly visiting individual retailers. | 
| Shopper using desktop or phone browser |  Access a responsive and usable application. | 
| User with accessibility needs | Adjustable text size, meaningful labels, keyboard navigation, and compatibility with assistive technology. |
| Development team | Testable requirements, modular architecture, and manageable development costs. |
| Retailer / external data provider | Appropriate use of product information and compliance with API usage restrictions. |
| Course evaluator / se-agent workflow | Measurable requirements, traceability, documented engineering decisions, and responsible AI-assisted development. |

### User stories and acceptance criteria
1. **As a shopper, I want to access my locally saved wishlist without providing personal information.** Acceptance: creating and selecting an approved local profile opens its associated wishlist without requiring credentials or PII.
2. **As a shopper, I want to save clothing items and their product links.** Acceptance: saved items remain available after reloading the application.
3. **As a shopper, I want to organize clothing into categories.** Acceptance: selecting a category displays only items assigned to that category.
4. **As a shopper, I want to view current price and stock information.** Acceptance: supported products display variant-specific prices, currency, availability, and data freshness.
5. **As a shopper, I want to know when an item's price decreases.** Acceptance: a decrease between two valid price observations generates an in-app notification.
6. **As a shopper, I want to know when my selected clothing size becomes available.** Acceptance: a change from unavailable to available generates an in-app restock notification.
7. **As a shopper using a phone or assistive technology, I want accessible controls.** Acceptance: core functions remain usable through keyboard navigation, narrow viewports, and 200% browser zoom.

### Requirements table

| ID | Type | Requirement (testable sentence) | Priority | Acceptance test (input → expected result) |
|---|---|---|---|---|
| R1 | F | The application shall support local profile creation and selection without authentication credentials or PII. | Must* | Create two profiles and save an item under one → the item does not appear under the other during normal application use. |
| R2 | F | The application shall allow users to save, edit, and delete clothing items and valid HTTPS product URLs using browser-local storage. | Must | Save an item and reload → the item remains visible; edit or delete it → the corresponding change persists after reload. |
| R3 | F | The application shall support category creation, assignment, deletion, and filtering. | Must | Save two items in different categories and select one category → only matching items appear. |
| R4 | NF (performance) | The application shall display locally saved items without waiting for external API responses. | Should | With 100 saved items in a loaded desktop Chrome session, disable the network and open MyClothes → the local wishlist appears within three seconds. |
| R5 | NF (accessibility) | The application shall support keyboard navigation, responsive layouts, meaningful labels, and browser text enlargement. | Must | Navigate the core controls using a keyboard and zoom to 200% → saving, filtering, and refreshing remain usable. |
| R6 | NF (privacy/security) | The application shall not collect PII, passwords, or API credentials. User inputs and external URLs shall be validated. | Must | Inspect forms, storage, and outgoing requests; submit a prohibited URL scheme → no PII or credentials are collected and the unsafe URL is rejected. Delete local data → associated records are removed. |
| R7 | NF (cost) | The application shall operate without external AI model dependencies and minimize unnecessary API requests. | Must* | Inspect application dependencies and network requests → no external AI model is invoked during normal operation. |
| R8 | F | The application shall retrieve variant-specific price, currency, and stock information from an approved external data source. | Must* | Refresh a supported product → display its selected variant's price, availability, currency, and last successful update time. If retrieval fails, retain previous information and display a stale-data warning. |
| R9 | F | The application shall detect when a selected clothing variant returns to stock. | Must* | Previous availability is false and current availability is true → display an in-app restock notification. Unchanged or unknown availability shall not generate a restock notification. |
| R10 | F | The application shall detect price decreases for the same clothing variant and currency. | Must* | Previous price is CAD 795 and current price is CAD 675.75 → display a CAD 119.25 price decrease notification. Unchanged prices or different currencies shall not generate a price decrease notification. |
| R11 | F | Compare prices for identical clothing products across multiple retailers. | Deferred* | Not applicable until a reliable product-matching method is established and approved. | 


*Proposed requirements and priority changes requiring team and instructor approval. R8–R10 also require permission to use the external data provider.

### Out of scope

- Password-based authentication and credential storage.
- Cross-device synchronization and cloud storage.
- Continuous background price and stock monitoring.
- Push notifications outside the application.
- Automatic retrieval from unsupported retailers.
- External AI-powered clothing recommendations.
- Cross-retailer price comparison during the initial release.

### Requirements removed or deferred as unnecessary, and why
- **Secure authentication:** Conflicts with the client-side architecture and privacy restrictions.
- **Clothing recommendations:** Introduces unnecessary complexity and potential computational expenses.
- **Cross-retailer price comparison (R11):** Requires a reliable method of identifying identical products across different retailers, which has not yet been established.
- **Continuous monitoring:** Would require additional infrastructure outside the approved client-side architecture.


### Open questions
| Question | Proposed resolution | Status |
|---|-----|---|
| How will local profiles operate? | Use generated local identifiers without credentials or personal information. | Instructor approval required |
| What external data source will be used? | Within REST API, which has been technically validated through browser experiments. | Provider permission and instructor approval required |
| When will prices and stock be updated? | When the relevant application view opens or the user manually refreshes it, subject to usage restrictions. | Team confirmation required |
| Are price and stock tracking mandatory? | Promote R8–R10 to mandatory requirements because they provide value beyond ordinary bookmarks. | Team and instructor approval required |
| Is cross-retailer price comparison required? | Defer R11 from the initial release. | Scope approval required |
| Are clothing recommendations required? | Exclude recommendations from the initial application. | Scope approval required | 
| What accessibility features are required? | Keyboard navigation, responsive layout, 200% browser zoom, and compatibility with native browser or operating system assistive technology. | Team confirmation required |
| What happens when the API fails? | Retain previously saved information, display a warning, and prevent misleading notifications. | Team confirmation required |

### AI and Individual Contributions

AI assisted in formalizing user stories, identifying conflicting requirements, suggesting measurable acceptance criteria, and identifying potential technical solutions.

The Architect independently conducted four browser-based proof-of-concept experiments on November 30, 2026, demonstrating product search, individual product retrieval, variant-specific pricing and stock information, and price and stock change detection using simulated historical observations.

The experimental findings informed the proposed revisions to R8–R10. The Product Owner and development team shall review and approve the revised requirements, priorities, and acceptance criteria before agent execution.

## 3. Models (Chapter 5)  Owner (Architect): Buraporn

### Context model

```mermaid
flowchart LR
    User[Shopper on desktop or mobile browser] -->|Search, save, categorize, refresh| App[Clothing Tracker]
    App -->|Wishlist, prices, availability, notifications| User
    App -->|Save items, categories and observations| Storage[(Browser localStorage)]
    Storage -->|Previously saved information| App
    App -.->|Product search and retrieval requests| API[Within API - Pending Approval]
    API -.->|Product prices, variants and stock information| App
```

**Inside boundary:**  HTML, CSS, JavaScript, local profile entry, clothing management, category management, price comparison, stock tracking, notifications, input validation, and data access services. 
**Outside boundary:** Browser storage, the external product data provider, and retailer websites.
Browser-based access to Within was successfully tested without requiring a custom backend or API credentials. Integration remains subject to provider permission and instructor approval. Products not supported by the approved provider may be saved manually without automatic updates.

### Use case / sequence for saving an item

1. The user enters or selects a local profile, subject to the approved R1 requirements.
2. The user opens Explore and searches for clothing products or manually enters a clothing item.
3. For supported products, the application requests product information from the approved API.
4. The application displays the product name, price, currency, and size availability.
5. The user selects a product, clothing variant, and optional category.
6. The application validates the product information and user inputs.
7. The item service saves the clothing record and initial price and stock observations to browser localStorage.
8. MyClothes displays the saved item.
9. After reloading the application, the saved item remains visible.
10. If input validation or storage fails, the application displays an appropriate error message.

### Use case / sequence for Updatinf Price and Stock
1. The user opens MyClothes or selects the refresh action.
2. The application retrieves the saved product identifier, boutique identifier, and selected clothing variant.
3. The API adapter requests updated product information.
4. The application validates the returned price, currency, and stock information.
5. The price and stock tracking services compare the new information with the previous successful observations.
6. If the selected variant's price decreases in the same currency, the application displays an in-app price decrease notification.
7. If the selected variant changes from unavailable to available, the application displays an in-app restock notification.
8. The application saves the updated observations and records the retrieval time.
9. If retrieval fails or the selected variant cannot be found, the application retains the previous information, identifies it as stale or unavailable, and does not generate misleading notifications.
### Class / data model (proposed)

- **LocalProfile:** id, createdAt. Contains a generated local identifier without personal information or authentication credentials. Retention of this entity depends on the approved resolution of R1.
- **ClothingItem:** id, profileId, providerProductId, providerBoutique, name, url, categoryId, selectedVariant, createdAt, lastUpdatedAt.
- **Category:** `id, profileId, label. Used to organize and filter saved clothing items.
- **PriceObservation:** itemId, variant, amount, currency, observedAt, source.
- **StockObservation:** itemId, variant, availability, observedAt, stockCheckedAt, source.

**Relationship:** 
- One local profile can contain multiple clothing items and categories if local profiles are retained.
- A clothing item may belong to one category.
- A category may contain multiple clothing items.
- A clothing item may contain multiple price and stock observations.
- Price and stock observations correspond to the selected clothing variant.
- External product identifiers and boutique identifiers are retained to support subsequent retrieval.
- Only information required for application functionality shall be stored. Personal information, credentials, and unnecessary external product metadata shall not be retained.

### State model

- **App navigation:** Profile Entry → Explore or MyClothes; Explore ↔ MyClothes.
- "logged in "means selected local profile
- **Item save:** Editing → Validating → Saved or Error.
- **Product retrieval:** Not Checked → Loading → Available, Unavailable, or Error.
- **Price tracking:** Previous Price → Refreshing → Decreased, Increased, Unchanged, or Unknown.
- **Stock tracking:** Previous Availability → Refreshing → In Stock, Out of Stock, or Unknown.
If product retrieval fails, the previously saved information is retained and identified as stale. A missing product variant shall not automatically be interpreted as out of stock.

Notifications shall only be generated when valid previous and current observations establish a price decrease or restock.

### Consistency check
- R1 maps to the approved local entry flow and profile model.
- R2 maps to the ClothingItem entity, item-saving sequence, and local persistence.
- R3 maps to the Category entity and filtering functionality.
- R4 maps to local wishlist availability without external API access.
- R5 maps to accessible user interfaces and interactions.
- R6 maps to data minimization, local storage, and privacy restrictions.
- R7 is not applicable to normal application operation because no external AI feature is proposed.
- R8 maps to the product retrieval process and PriceObservation entity.
- R9 maps to StockObservation and restock detection.
- R10 maps to PriceObservation and price decrease detection.
- R11 requires a separate approved method for matching identical products across retailers before price comparison can be implemented.

### AI and Individual Contributions

AI assisted in identifying a potential external product data source, developing experimental JavaScript code, and suggesting revisions to the system models.

The Architect independently conducted four browser-based feasibility experiments on November 30, 2026. These experiments successfully demonstrated product search, individual product retrieval, access to variant-specific price and stock information, and change detection using simulated historical values.

The experimental findings informed the revised context model, data model, and price and stock update sequences. Final adoption of the external data source and associated requirements remains subject to team review, provider permission, and instructor approval.

## 4. Architecture (Chapter 6)  Owner (Architect): Buraporn

### Architectural Pattern

The application will utilize a layered client-side architecture consisting of three layers:
- Presentation layer: HTML, CSS, and JavaScript for user interaction and information display.
- Business logic layer: JavaScript services responsible for clothing management, category organization, price comparison, stock tracking, and notifications.
- Data access layer: Browser localStorage for saved clothing items and an external API adapter for retrieving product information.
- This architecture separates the responsibilities of application components, allowing individual components to be maintained or modified without significantly affecting the rest of the application.

### External Price and Stock Retrieval
Within REST API has been identified and technically validated as a potential external data source for clothing price and stock information.
Four proof-of-concept experiments were conducted using JavaScript in a web browser:
1. Successfully retrieved multiple clothing products.
2. Successfully retrieved an individual product using its identifier.
3. Verified the availability of product prices, currency, sizes, and stock information.
4. Successfully detected price decreases and stock availability changes using simulated historical values.
The results demonstrate that product information can be retrieved directly from a browser without requiring a custom backend or API credentials.
The application will retrieve updated information when the user opens or manually refreshes the relevant application view, subject to approved API usage restrictions. Previous and newly retrieved values will be compared to identify price decreases and changes in size availability.
The adoption of Within remains subject to data provider permission and instructor approval.

### Non-functional Requirements
The architecture supports local data persistence, accessibility, modularity, maintainability, privacy, and computational efficiency. No external AI model is required during normal application use.

### Alternatives Considered
- Server-backed architecture: Rejected because it conflicts with the no-backend constraint.
- Direct retailer website scraping: Rejected due to browser access restrictions, reliability concerns, and potential violations of retailer policies.
- Manual price entry: Retained as a fallback if external API integration is unavailable or not approved.
- External API integration: Technically validated and recommended, subject to approval.

### Privacy and Security
The application shall not collect personally identifiable information, passwords, or API credentials. Saved wishlist information will remain in browser localStorage.
External requests shall be limited to necessary product search and retrieval information. User-entered URLs shall be validated, and external data shall be rendered as text rather than executable HTML.
Local storage shall not be represented as secure authentication or protected account storage. Users shall be able to delete locally stored wishlist information.

### Failure Handling
If the external API becomes unavailable, the application shall retain previously saved product information and display its last successful update time. Outdated information shall be clearly identified, and the application shall not generate misleading price or stock notifications.
Core wishlist and category management functions shall remain available without access to the external API.

### Architectural Limitations
The application is limited to products supported by its approved external data provider. Continuous background monitoring, cross-device synchronization, and secure online authentication are outside the scope of the client-side architecture.

### Architectural Decision Log
| ID	| Decision	| Justification	Status |
|---|-----|-----|
| D1	| Static HTML, CSS and JavaScript	| Meets project constraints |	Pending team confirmation |
| D2	| Browser localStorage	| Provides local data persistence |	Pending team confirmation |
| D3	| Within API adapter |	Supported by four successful experiments	| Permission pending |
| D4	| Refresh-based updates |	Does not require background services |	Recommended |
| D5	| No external AI model	| Reduces cost and complexity	| Recommended |
| D6	| Retain last known data if API fails |	Improves reliability |	Recommended |
| D7	| No password-based authentication |	Addresses privacy concerns |	Pending scope approval |

### AI and Individual Contributions
AI assisted in identifying a potential external API, developing proof-of-concept experiments, and suggesting architectural improvements.

The Architect independently executed four browser-based experiments, examined the returned product data, and validated the feasibility of product retrieval and change detection. The results were used to inform the revised architectural design. Final architectural decisions remain subject to team review and approval.

## 5. Design and implementation (Chapter 7)  Owner: Kendall Van Beveren

### Modules and owners

| Module | Owner | Responsibility |
|----|-----|-----|
| login.html and login.js | Kendall Atkins | Local profile creation, selection, and entry flow without authentication or PII (R1). |
| explore.html and explore.js | Maimuna | Product discovery, search, variant selection, price and stock display, and adding products to the wishlist (R2, R8). |
| myclothes.html and myclothes.js | Buraporn | Display saved items, category organization, price history, stock availability, refresh controls, and in-app notifications (R2, R3, R8–R10). |
| itemService.js | Kendall Van Beveren | Validate, create, update, and delete clothing records without DOM dependencies (R2, R6). |
| categoryService.js | Buraporn | Category creation, deletion, item assignment, and filtering (R3). |
| profileService.js | Kendall Atkins | Manage anonymous local profile identifiers, profile-specific records, and profile deletion (R1, R6). |
| storageAdapter.js | Kendall Van Beveren |Store and retrieve local wishlist data, categories, price observations, and stock observations. Handle unavailable or malformed storage (R2, R4, R6). |
| priceProvider.js | Maimuna | Retrieve and normalize product prices, currency, variants, and stock information from the approved API. Handle failed requests and unavailable data (R8). |
| trackingService.js | Buraporn (proposed) | Compare previous and current price and stock observations, detect changes, and generate notification data (R9, R10). |
| styles.css | Kendall Atkins | Responsive layout, text scaling, keyboard focus visibility, and accessible visual elements (R5). |
| profile.test.js, items.test.js, categories.test.js, tracking.test.js, and other uniquely named test files | Kendall Van Beveren | Unit tests, integration tests, boundary conditions, failure scenarios, and browser-level acceptance checks. |

- **Logic apart from display:** Validation, CRUD operations, category filtering, external data retrieval, and price and stock comparison shall be implemented in separate JavaScript services. UI controllers shall collect user input, invoke services, and display results.
- **Design patterns (proposed):** The application uses a layered architecture, a storage adapter for local persistence, and a provider adapter for external product data. Price and stock comparison logic is separated from both the provider and presentation layers.
- **Code/libraries to reuse and licenses:** Native browser APIs, including DOM, Fetch API, and localStorage, shall be used to minimize external dependencies. External product data shall only be retrieved from an approved provider in compliance with its usage terms.
- **Branching/review rule (proposed):** Changes to the specification and implementation shall be reviewed by at least one other team member before merging.
- **Known technical debt:** Browser-based product retrieval has been technically validated through four proof-of-concept experiments. Remaining limitations include external API permission, data freshness, service availability, browser storage limitations, and the absence of continuous background monitoring and cross-device synchronization.
- **AI contribution:** AI assisted with identifying a potential API, developing feasibility experiments, and suggesting module responsibilities. The Architect independently executed the experiments and examined the returned data to establish the responsibilities of the price provider and tracking services. Module assignments and architectural changes shall be reviewed by the team.

## 6. Testing (Chapter 8)  Owner (Quality lead): Kendall Van Beveren

### Requirement-to-test map

| Requirement | Test (planned file::name) | Type | How we will check it can fail |
|-----|-----|-----|------|
| R1 | profile.test.js::creates_and_enters_local_profile | Unit + system | Disable profile persistence or selection logic; the test should fail. |
| R2 | items.test.js::saves_item_and_restores_after_reload | Unit + system | Disable storage writes; saved items should fail to persist after reloading. |
| R3 | categories.test.js::filters_items_by_category | Unit + component | Return all items regardless of category; the filtering test should fail. |
| R4 | performance.test.js::loads_within_three_seconds | System | Introduce a delay exceeding three seconds under the defined testing conditions. |
| R5 | accessibility.test.js::keyboard_and_zoom_controls_usable | User + system | Remove keyboard access to the Save button or inspect for unusable controls at 200% zoom. |
| R6 | privacy.test.js::does_not_collect_pii | Component + system | Introduce a required email field or personal information storage; the test should fail. |
| R6 | privacy.test.js::rejects_unsafe_urls | Unit | Disable URL validation and submit a prohibited URL scheme; the test should fail. |
| R6 | privacy.test.js::deletes_local_data | Component + system | Disable data deletion; stored records should remain and cause the test to fail. |
| R7 | architecture.test.js::requires_no_external_ai | Architecture review | Introduce an unauthorized external AI dependency; the verification should fail. |
| R8 | priceProvider.test.js::retrieves_product_information | Integration | Return missing or invalid price, currency, or variant information; the response validation test should fail. |
| R8 | priceProvider.test.js::handles_api_failure | Integration | Simulate an API failure; the test should fail if previous data is lost or no warning is displayed. |
| R9 | tracking.test.js::detects_restock | Unit + component | Simulate a selected variant changing from unavailable to available; the test should fail if no restock notification is generated. |
| R10 | tracking.test.js::detects_price_decrease | Unit + component | Simulate a price decrease from CAD 795 to CAD 675.75; the test should fail if the CAD 119.25 decrease is not correctly detected. | 
| R10 | tracking.test.js::ignores_unchanged_price | Unit | Provide identical previous and current prices; the test should fail if a price decrease notification is generated. |
| R10 | tracking.test.js::handles_currency_mismatch | Unit | Provide prices in different currencies; the test should fail if a direct price comparison is performed. |
| R11 | Deferred pending scope approval | N/A |A reliable method for matching identical products across retailers must be established before testing. |

### External API Feasibility Testing

Four proof-of-concept experiments were conducted on November 30, 2026, to evaluate the feasibility of retrieving clothing price and stock information directly from a browser.
| Test ID | Test description | Expected result | Actual result | Status |
|-----|-----|-----|-----|-----|
| POC-01 | Product search | Retrieve multiple clothing products from the API. | Three clothing products were returned. | Passed |
| POC-02 | Individual product retrieval | Retrieve a specific product using its identifier. | The requested product was successfully returned. | Passed |
| POC-03 | Product data validation |  Retrieve variant-specific prices, currency, and availability. | All required fields were available. | Passed |
| POC-04 | Price and stock change detection | Detect a price decrease and restock using simulated historical values. | A CAD 119.25 price decrease and a restock notification were generated. | Passed | 

These experiments demonstrate the technical feasibility of browser-based price and stock retrieval without a custom backend or API credentials.

The experiments do not constitute complete application testing. External API integration remains subject to provider permission and instructor approval.

### Five most important tests (input → expected result)

1. **Profile entry (R1):** Create two anonymous local profiles and select one → its MyClothes view opens without requiring PII or displaying items associated with the other profile during normal application use.
2. **Item persistence (R2):** Enter an item name and valid product URL, save, and reload → the item and link remain available in MyClothes.
3. **Category organization (R3):** Save a shirt under “Tops” and shoes under “Shoes”; filter “Tops” → the shirt appears and the shoes do not.
4. **Price decrease detection (R8, R10):** Provide a previous price of CAD 795 and a current price of CAD 675.75 for the same clothing variant → an in-app notification displays a CAD 119.25 price decrease.
5. **Stock availability detection (R8, R9):** Provide a previous stock status of unavailable and a current status of available for the selected variant → an in-app restock notification is displayed.

### Edge cases

- **R1:** Empty or duplicate local identifiers, missing profiles, cleared storage, and multiple profiles within the same browser.
- **R2:** Empty item names, invalid or unsafe URLs, very long URLs, duplicate items, and storage quota errors.
- **R3:** Empty categories, duplicate category labels, deleted categories, and large numbers of saved items.
- **R4:** Slow or unavailable external API, unavailable browser storage, and large wishlists.
- **R5:** Keyboard-only navigation, 200% browser zoom, and small screen sizes.
- **R6:** Unsafe URLs, malicious input, unintended PII collection, and local data deletion.
- **R8:** API connection failures, invalid product identifiers, missing variants, incomplete responses, and outdated information.
- **R9:** Unchanged stock availability, missing stock information, and repeated refreshes without availability changes.
- **R10:** Unchanged or increased prices, different currencies, missing prices, and repeated refreshes without price changes.

### User testing

At least one participant outside the development team who regularly saves clothing links shall be recruited for user testing. The participant will be asked to complete the following tasks without guidance:

- Create or enter a local profile, if approved.
- Search for and save a clothing item.
- Assign the item to a category and locate it using category filtering.
- Refresh the item's price and stock information.
- Identify and interpret price decrease and restock notifications.

Keyboard-only navigation and usability at 200% browser zoom shall also be evaluated. Task completion, errors, and user feedback shall be recorded.

### Not testing (initially)

Continuous background monitoring, cross-device synchronization, secure online authentication, cross-retailer price comparison (R11), and AI-powered recommendations are excluded from initial testing, subject to approved project scope.

Live API integration tests shall only be conducted using a permitted and instructor-approved data source. Simulated historical observations may be used to test price and stock change detection.

### Test command

The proposed testing approach uses native JavaScript test assertions and a browser-based test runner (`tests.html`) to minimize external dependencies and comply with the no-build and flat file requirements.

Application tests will be executed by opening the test runner in a supported browser through a local static server.

The course framework preflight command, `uv run pytest`, shall be executed separately to verify the se-agent framework. Framework tests and application-specific tests shall be reported separately.

Four browser-based proof-of-concept experiments have been completed successfully. The complete application's tests have not yet been implemented or executed.

### AI and Individual Contributions

AI assisted in proposing traceable tests, identifying edge cases, developing fault-injection strategies, and preparing feasibility experiments.
The Architect independently executed four browser-based experiments on November 30, 2026, demonstrating product search, individual product retrieval, variant-specific price and stock retrieval, and price and stock change detection using simulated historical values.
The team shall review the proposed application tests, confirm their acceptance criteria, and document actual execution results. Successful testing shall not be claimed without supporting evidence.

## 7. Evolution (Chapter 9)  Owner: Kendall Atkins
- **Most likely future change:** Expand automatic price and stock tracking to additional clothing retailers and external data providers. The initial application will be limited to products supported by the approved data provider.
- **Impact analysis:** Supporting additional data providers would primarily affect R8–R11, the system context model, the product data model, priceProvider.js, and external API integration tests. Minor changes may also be required in Explore and MyClothes to display different retailers and data sources. Existing wishlist management, category organization, and local storage functionality should remain largely unaffected.
- **Estimated time:** Approximately 6–10 development hours for integrating one additional provider with compatible browser-accessible endpoints, including documentation review, API feasibility testing, adapter implementation, and integration testing. This estimate assumes that the provider is approved and does not require a backend or authentication credentials.
- **Design choice to ease change:** External API retrieval shall be isolated within a provider adapter. Product information returned by different providers shall be normalized into a consistent internal data format. Price and stock comparison logic shall remain separate from external data retrieval and presentation logic. This separation allows additional providers to be integrated without requiring major changes to the existing application.
- **Sustainability and maintainability:** The application shall minimize external dependencies, unnecessary network requests, and computational expenses. Documentation and requirement-to-test traceability shall be maintained as the application evolves.
- **AI and Individual Contributions:** AI assisted in identifying potential future improvements and estimating their implementation impact. The Architect independently conducted four feasibility experiments that demonstrated browser-based product retrieval and price and stock change detection. These findings informed the proposed provider adapter design. The team shall review and confirm the estimated development effort and future evolution priorities.

## 8. Decisions we are least sure about

| Risk or uncertainty | Current findings | Mitigation strategy |
|----|----|----|
| Automatic price and stock retrieval | Four proof-of-concept experiments successfully demonstrated browser-based product retrieval and change detection. |  Use the Within API through a separate provider adapter, subject to approval. |
| External API permission | Technical accessibility has been verified, but usage permission and instructor approval remain pending. | Obtain permission before integrating the API into the application. |
| API availability | The external API may become temporarily unavailable. | Retain previously saved information and display an appropriate warning. |
| Data accuracy and freshness | Price and stock information depends on the provider's retailer synchronization. | Display the last successful retrieval and stock verification timestamps. |
| Limited retailer coverage | Automatic tracking is limited to products supported by the approved provider. |  Allow unsupported clothing items to be saved manually without automatic updates. |
| API changes | The provider may modify its response structure or endpoints. | Isolate external data retrieval within priceProvider.js to minimize the impact on other components. |
| Local profiles and privacy | Browser-local profiles do not provide secure authentication. | Avoid collecting personal information and credentials. Allow users to delete locally stored data. Obtain instructor approval for the local profile design. |
| Browser storage limitations | Saved information may be lost if browser data is cleared. |  Inform users of local storage limitations and handle storage errors appropriately. |
| Cross-retailer price comparison | A reliable method for identifying identical products across retailers has not been established. | Defer R11 pending team and instructor approval. |
| Excessive API requests | Frequent requests may introduce performance problems or exceed provider usage limits. | Restrict requests to approved search and refresh operations. |

### Out-of-scope functionality
- Continuous background price and stock monitoring.
- Cross-device synchronization.
- Secure online authentication.
- Automatic retrieval from unsupported retailers.
- External AI-powered recommendations.

### AI and Individual Contributions

AI assisted in identifying potential risks, suggesting mitigation strategies, and developing feasibility experiments. The Architect independently conducted four browser-based experiments to evaluate external product retrieval and price and stock change detection.

The experimental results reduced uncertainty regarding the technical feasibility of automatic retrieval. Remaining risks concerning external API permission, privacy, reliability, and project scope must be reviewed and addressed by the team before agent execution.

## 9. Run plan and cost (se-agent)  Owner (Prompt engineer): Maimuna

### Project prompt and reusable engineering prompts
The team will prepare one self-contained project-specific Markdown prompt named teamXX_project.md, following the required eight-section structured prompt format.
The project prompt will leverage the four existing software engineering prompts:
| Existing prompt | Project-specific responsibility |
| ch05_process_model.md | Generate system context, structural, interaction, and behavioral models for Clothing Tracker. |
| ch06_architecture.md | Establish the layered client-side architecture, storage adapter, approved external API adapter, and architectural decisions. |
| ch07-design.md | Generate modular HTML, CSS, and JavaScript components consistent with the approved requirements and architecture. |
| ch08-software-testing.md | Generate application-specific tests, acceptance checks, failure scenarios, and requirements-to-test traceability.| 
The existing engineering prompts will not be duplicated or modified. The prompt router will coordinate the engineering agents.

### Planned execution
The final project will use one consolidated project prompt rather than three independently submitted implementation prompts.

The instructor will select and configure the AI model, estimate execution costs, approve execution, and manage the se-agent framework.

### Cost management
| Cost category | Management approach |
|----|----|
| Development agent execution | Estimated using the se-agent cost estimator. |
| Application AI usage | No external AI model is required during normal application operation. |
| External product API | Subject to approved usage terms, request limits, and applicable fees. |
| Application infrastructure | No custom backend, cloud database, or paid hosting is required. |

The project prompt shall minimize redundant instructions, unnecessary dependencies, excessive output, and computationally expensive functionality.

### Cost estimation command
***uv run python cost_estimate.py team03_project.md***
The estimator provides Light, Typical, and Heavy execution scenarios. Actual execution costs may differ from these estimates.
The final cost estimate will be reviewed before instructor-authorized agent execution.

### Preflight checklist
- [ ] Full Specification reviewed and approved.
- [ ] Run Brief completed and verified.
- [ ] External data source approved.
- [ ] Privacy and security concerns resolved.
- [ ] Course framework tests verified using uv run pytest, where required for the Full Specification assignment.
- [ ] Final project prompt contains all eight required sections.
- [ ] All four existing engineering prompts are referenced.
- [ ] Mandatory requirements have measurable acceptance criteria.
- [ ] Generated source files are requested in a flat file layout.
- [ ] Project prompt reviewed by all team members.
- [ ] Estimated execution costs reviewed through the instructor-managed process.
- [ ] Instructor approval obtained before paid execution.

### AI and Individual Contributions
AI assisted in identifying the reusable engineering prompts, organizing the proposed execution plan, and suggesting cost-control strategies.

The team is responsible for reviewing the final project prompt, validating its consistency with the approved Full Specification and Run Brief, and documenting its engineering decisions.

No paid agent execution or completed cost estimation is claimed without actual supporting evidence.

## 10. Run Brief

The Run Brief is a **separate file** at `docs/RUN_BRIEF.md`. It is what se-agent reads, and it must be **4,000 characters or fewer**. The agents do not read this Full Spec.

- **Source for Run Brief:** The uploaded `BRIEF_TEMPLATE.md` contains the current project brief. Copy it to `docs/RUN_BRIEF.md` after removing instructional quote lines and resolving contradictory scope items.
- **Keep:** Main clothing-wishlist problem, browser users, R1–R3 Must-dos, three static HTML pages/no backend/no build step, browser-local data, no PII, AI cost ceiling, out-of-scope items, and acceptance checks.
- **Cut:** Process reasoning, stakeholder table, models, decision log, and detailed testing discussion; those remain in this Full Spec.
- **Translate:** Local storage and privacy become explicit constraints; the layered design becomes a one-sentence architecture description; tests become observable acceptance checks.
- **Characters in current uploaded brief:** TODO: check the final copied and edited `docs/RUN_BRIEF.md`, not merely the upload.
- **What we cut to fit and why safe:** TODO: record actual edits once the final Run Brief is prepared. Removing template instructions is safe because they are guidance to authors, not application behavior.
- **Length check:**

```bash
python -c "print(len(open('docs/RUN_BRIEF.md', encoding='utf-8').read()))"
```

- **AI contribution:** AI identified what to retain and defer; the final Run Brief has not been created or measured here.

## 11. Presentation notes (six beats; every member speaks)

| Beat | Who | One sentence we will say |
|---|---|---|
| 1. Problem, user, Must-dos (Ch 4) | Kendall Atkins | “Clothing Tracker helps shoppers save and organize retailer links through a local profile, item storage, and categories.” |
| 2. Process choice and Definition of Done (Ch 2, 3) | Maimuna | “We propose incremental delivery, completing and testing the three Must-dos before attempting uncertain price integrations.” |
| 3. Context model and one more model (Ch 5) | Buraporn | “The browser app stores profile, item, and category records locally, while external retailer data remains an optional integration.” |
| 4. One architecture decision: chosen, rejected, requirement (Ch 6) | Buraporn | “A layered static-client design supports local storage and privacy (R4, R6) without introducing a backend.” |
| 5. Three most important tests and how we know they can fail (Ch 8) | Kendall Van Beveren | “We will test profile entry, item persistence, and category filtering, then deliberately break their logic to verify that the tests catch failures.” |
| 6. Likely change, Run Brief, cost plan (Ch 9, 4) | Maimuna | “Price and stock updates are the likely next change; we will isolate their integration and estimate se-agent costs before each planned run.” |

