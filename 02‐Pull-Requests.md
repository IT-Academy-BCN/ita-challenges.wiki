# Create first Branch and first PR (onboarding)

Familiarize yourself with the basic usage of Git and make your first contribution to the project without affecting the rest of the team.


### 1\. Create a branch from `develop`

Open the terminal inside the cloned project and run:

`git checkout develop`

`git checkout -b feature/<your-name>-onboarding`

Replace `<your-name>` with something identifiable.

* * *

### 2\. Edit the `contributors.md` file

📍 Go to the root folder of the project and open the `contributors.md` file.     
Add your full name at the end of the list, following the same format as the existing entries.

* * *

### 3\. Save and push your changes

`git add contributors.md`

`git commit -m "Add <your-name> to contributors.md"`

`git push origin feature/<your-name>-onboarding`

* * *

### 4\. Open your Pull Request (PR)

Go to GitHub and open a new PR from your feature branch to `develop`.

✅ Use the following format for the title:

`chore(contributors): add <your-name> to contributors.md (#taigaTaskId)`

Example:

`chore(contributors): add Alex Garcia to contributors.md (#102)`

📝 **Important:**

Add a short description to your PR explaining the purpose. For example:

> Added Alex Garcia to the contributor’s list as part of the onboarding process.

This helps reviewers understand the context and confirms that you’re following the onboarding flow correctly.

🔍 **Tip:**

You can check previously merged PRs for inspiration on structure and tone. Look for closed PRs titled like `chore(contributors): add ...` in the repository history.


# PR Workflow

Follow the correct process to ensure that your tasks are visible, reviewable, and validated by the tech team.                    
This applies to **any contribution**, whether during onboarding or regular sprint work.


### 1\. 📝 Create (if needed) or Locate Your Task in Taiga

* **If you’re already in a sprint**: Use the user story tasks you created at the beginning of the sprint.
* **If you’re in the onboarding phase:** You need to create a new specific task:
* Go to the current sprint in Taiga
* Click `+` in the column:

![](https://media-protected.taiga.io/attachments/3/7/0/3/728d2393a5d8620548d922c156fd6ec64d2b57d468c8f501ca4aee6d8acd/image.png?token=aWYvPw%3AlNMJ0jvnz6yecNTXpj_wT6G2y1izJO9E4k22neNpxCtrXkuwECoSoy_qkiuLkSJwtLMLlwomPcA_IQJdIIXqgA#_taiga-refresh=wikipage:4213724)

* Add title:
* `Add <your-name> to contributors.md` for **onboarding**
* Description of the task objective as functional as possible (someone who is not technically qualified should be able to understand the objective of the task)
* Add a complete description within the task. It should specify the functional objective of the task, and what technical changes you commit to implementing and submitting at the end of the sprint.
* Assign it to yourself

### 2\. 🛠️ Move the Task Through the Taiga Workflow

Use the following statuses at each stage of your task’s lifecycle:

| **Task Status** | **When to Use It** |
| --- | --- |
| Nueva | The task is being defined. The objective, changes to be implemented, etc. are being detailed. |
| En Curso | When you start working on the task. |
| Lista para testear | When your PR is pending review by a colleague. They will review the PR checklist document. |
| Lista para validar | After at least one peer has approved the PR, it will be ready for validation by the mentor or technical lead. |
| Lista para desplegar | \- **Frontend**: It does not go through this column since when the PR is merged into develop it is automatically deployed to development via CI/CD. - **Backend**: Necessary. The task its approved, but manual deployment is pending. |
| Hecha | After the feature has been deployed and passes a smoke test in the dev environment. Check out the Taiga Wiki document "definition of done" |
| Necesita información | The task is blocked because you need help from a classmate. |

### 3\. 🔁 PR Review Workflow

* Create a PR from your feature branch to `develop`

👉 If you're in the onboarding phase, check out this specific guide to creating your first PR:

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding) 

✅Check that your PR meets the necessary requirements indicated at:

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist) 

Note: This checklist is not currently applicable for onboarding, but it's a good idea to familiarize yourself with it for when you have a PR within the sprint.

* Share your PR:
* If you know who’s available, assign them directly on GitHub
* Otherwise, share the link in the appropriate Discord thread:

`#PR Notifications FrontEnd`

`#PR Notifications Backend`

* Reviewers may take up to 1 day. If no response, notify your mentor.
* Apply any requested changes.
* Once your mentor approves it, merge the PR!









# Technical Guide: How to Split a Task into Mini Pull Requests (PRs)

### 🎯 **Purpose**     

The purpose of this guide is to help you split a technical task into **small, focused pull requests** that are easy to review, test, and merge.

Large PRs are harder to understand, more prone to bugs, and more likely to block other team members.            
By keeping PRs small (ideally **under 200–350 lines of code** and **5–7 files**), we improve:

* 🧠 Code quality and maintainability
* ⏱️ Review speed and feedback cycles
* 🤝 Team collaboration across backend, frontend, and QA

This approach is especially helpful when a single task involves:

* Touching multiple layers (controller, service, DTOs, DB, UI...)
* Adding new logic that benefits from isolated review
* Mixing structural refactors with new functionality

If the task is small or very localized, a single focused PR is enough.            
Use good judgment — the goal is **clarity and collaboration**, not unnecessary fragmentation.

📌 **Each mini PR should correspond to a technical task in Taiga.**          
This improves progress tracking, makes reviews easier to assign, and helps the whole team stay aligned.

* * *

### 🧩 **What is a Mini PR?**     

A mini PR is a small pull request focused on a specific technical change (e.g., creating an endpoint, connecting to a service, updating UI components).                 
Mini PRs are especially useful when a user story involves changes across multiple layers or technologies.

* * *

### 📦 **Example: Shared Functional Task**     

Issue #145 - _Users can mark a challenge as a favorite_                 
"As a registered user, I want to mark or unmark a challenge as a favorite so I can easily find it later."

* * *

### 🧱 **Technical Breakdown**

### **Backend (Java + Spring Boot)**     

**✅ PR 1/3 –** `feat(favorite): create POST /favorites/{challengeId} skeleton (#145)`

🔧 **Branch**: `feat/145/1-favorite-endpoint-skeleton`

🧩 **Includes**:

* `FavoriteController` with `POST /favorites/{challengeId}` route (stub only)
* OpenAPI/Swagger annotations
* DTO with basic validations (if needed)
* Empty method in `FavoriteService` (e.g. `createFavorite(...)`)

🧪 **Tests**:

* Controller test → returns `201 Created` with correct URI
* Basic validation for `challengeId` (e.g. not null, positive)

**✅ PR 2/3 –** `feat(favorite): integrate with User microservice and handle 404 (#145)`

🔧 **Branch**: `feat/145/2-user-integration-and-error-handling`

🧩 **Includes**:

* WebClient (or FeignClient) to check if the user exists
* Error handling: throw `UserNotFoundException` if not found
* Log errors and map exception to HTTP 404 using `@ControllerAdvice`

🧪 **Tests**:

* Unit test for the service (mock WebClient)
* Controller test → returns 404 with error JSON if user doesn’t exist
* (Optional) WireMock test for contract validation with external service

**✅ PR 3/3 –** `feat(favorite): persist favorite challenge in database (#145)`

🔧 **Branch**: `feat/145/3-persist-favorite`

🧩 **Includes**:

* Save the favorite in the database
* Apply integrity rules (e.g. prevent duplicates)
* Convert DTO to domain model (if needed)

🧪 **Tests**:

* Repository test → store and retrieve favorites correctly
* Service test → ensure business logic is respected during persistence

### **Frontend (Angular)**     

**✅ PR 1/2 –** `feat(challenge): add favorite button with mock service (#145)`

🔧 **Branch**: `feat/145/1-ui-mock-service`

🧩 **Includes**:

* Add favorite icon/button in `ChallengeCardComponent`
* Connect button to Angular service using a **mock API contract** (fake backend)
* Simulate favorite/unfavorite logic with mock responses
* Basic UI states (toggle icon)

🧪 **Tests**:

* Component unit tests (button rendering, click triggers)
* Service unit tests with mock backend

**✅ PR 2/2 –** `feat(challenge): replace mock with real API integration (#145)`

🔧 **Branch**: `feat/145/2-real-api-integration`

🧩 **Includes**:

* Replace mock service with real HTTP calls to backend API
* Handle real loading, error, and success states
* Update UI based on real API responses
* Optional: error feedback (snackbar, toast)

🧪 **Tests**:

* Integration tests with real backend service (can be mocked in tests)
* Component tests verifying UI reacts correctly to real API calls

* * *

### 🧱 **Two Ways to Organize Branches for Mini PRs**

**1\. Independent PRs targeting the base branch (**`develop`**)**     

Each PR is based directly on `develop` or on a shared base branch like `feature/145-main`.                 
You can work on and merge them independently.

Example branches:     

• feature/145-add-endpoint                 
• feature/145-connect-service                 
• feature/145-error-handler

✅ Best when tasks do **not depend** on each other.

**2\. Stacked PRs (chained branches)**    

Each PR depends on the previous one and is merged in order.

Example branches:    

• feature/145-step-1 ← based on `develop`                 
• feature/145-step-2 ← based on `step-1`                 
• feature/145-step-3 ← based on `step-2`

✅ Best when tasks are sequential (e.g., you can’t connect a service before the endpoint exists).

* * *

### 🧪 About Tests and PR Size

While we aim to keep mini PRs small, it’s perfectly valid for a PR to grow slightly when tests are added, especially:

* If multiple test cases are required to ensure behavior and edge cases
* If mocking or integration setup adds extra lines or files
* When Sonar requires additional coverage to pass the Quality Gate

📌 Tests are not overhead — they are part of the delivery.          
If tests push your PR over the ideal LOC or file count, that's acceptable as long as the PR remains focused and clean.

✅ Prioritize test quality and PR clarity over staying under a strict size limit.   

🛠️ You can still split the PR into logic vs. integration if the test suite becomes too heavy.

* * *

### ✅ **Best Practices**     

For general best practices, see the PR Checklist which explains naming, description, testing, etc.

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist)



# PR Review Checklist 

### ✅ **Checklist for Approving a Teammate's Pull Request**

This checklist should be used by the person reviewing a pull request before approving it.          
The goal is to ensure the submitted code is clean, maintainable, and functionally correct, and that it aligns with the user story defined at the beginning of the sprint.

🧩 Even if you're not the mentor, your review is key to the project's quality and to collective learning.          
💡 Reviewing PRs is also a great way to learn. The more you review, the better your own code becomes.

* * *

### ✅ 1. 🎯 Purpose & Documentation

**The PR must have a clear, focused goal and be well documented.**

#### 🎯 Purpose

* The PR has a specific objective, aligned with the Taiga user story
* It doesn’t include unrelated changes ("while I was here, I also...")
* If the story is large, the PR is part of a well-structured split into smaller parts
* It doesn’t mix features, fixes, and refactors
* Includes the PR author self-assessment (see end)

#### 📝 Documentation

**1- The PR title is concise and clearly describes the change**          
➡️ Use this format: `type(module): short description (#taskNumberTaiga)`

✅ Examples:

```plaintext
feat(challenge): allow adding favorites (#145)
fix(auth): prevent JWT error on token expiration (#212)
chore(contributors): add Alex Garcia to contributors.yml (#101)
```

**2-**📌 **If splitting the task into mini PRs**, prepend the PR number:          
`PR 1/3 - feat(challenge): create POST /favorites/{challengeId} (#145)`

**3-**📚 **PR type reference:**

| Type | When to use it | Example |
| --- | --- | --- |
| feat | For new features or functionality | feat(user): add registration form |
| fix | For bug fixes | fix(login): handle invalid credentials |
| refactor | Internal code changes (no behavior) | refactor(user): extract logic |
| chore | Config, scripts, non-functional tasks | chore(deps): update ESLint config |
| docs | Changes to documentation | docs(readme): fix broken link |
| test | Adding or updating tests | test(user): add unit tests |

**4- 🧷 Naming Conventions: PR Title vs Branch Name**

* PR title must follow the format above
* Branch name should be clear, functional, and preferably include the Taiga task number

**Recommended branch name examples:**

`feat/taskNumberTaiga-registration-form`

`fix/taskNumberTaiga-token-expiration`

`chore/taskNumberTaiga-update-eslint-config`

📌 **If the user story is split into multiple PRs**, it is recommended to reflect the same numbering in the branch name for clarity and consistency between title and branch.

✅ **Examples**:

```plaintext
feat/taskNumberTaiga/1-form-ui
feat/taskNumberTaiga/2-api-integration
```

📌 These match the PR titles:

`PR 1/2 - feat(user): create registration form UI (#taskNumberTaiga)`       
`PR 2/2 - feat(user): connect registration form to API (#taskNumberTaiga)`

**5- The description explains what, why, and how**

**6- Linked to the correct Taiga user story**

**7- Includes test instructions, if needed**

**8- UI changes include screenshots or gifs**

**9- Review comments are addressed and marked as resolved appropriately**

⚠️ **Note on manual testing:**

> Manual testing should be done by the author of the PR.                                                 
> However, the reviewer is encouraged to test it locally if the change is complex, has significant functional impact, or if the description isn’t enough to fully understand the behavior.

⚠️ **Note on large endpoints:**

**📏 PR Size Recommendation (LOC & Files Changed)**

To make reviews faster, clearer, and easier for all teammates:

✅ The PR should **ideally not exceed ~350 LOC** (lines of code added + removed).

✅ The PR should **affect no more than 7 files**, unless strictly necessary.

![](https://media-protected.taiga.io/attachments/6/8/e/6/8cebe79b843677f642db63a2c63a0953cb7946933515887abb9b573ba1ef/image.png?token=aWYwGw%3AKqgOLwuHt9hf-b0QUtEFPgjyE7xE-LWIN0r6kNXfyT7oN2G4mRKcMiaoILWZHQzUH6iUlbmdS43jpYu8Xiv1xg#_taiga-refresh=wikipage:4230681)

ℹ️ _These are guidelines, not strict limits. Exceeding them is acceptable if the logic is cohesive and the code is clean — but be ready to justify it in the PR description_

📌 If the PR is too large:

Split it into **stacked PRs** (e.g., `PR 1/2`, `PR 2/2`).

Or break it down into smaller, functional changes that align with the user story.

* * *

### ✅ 2. 🔍 Code Quality & Best Practices

* The code follows best practices for the language (Java / Angular)
* Code is readable and easy to understand: clear naming, small focused functions, no unnecessary complexity
* Follows the project's style: indentation, structure, naming, folder organization
* No leftover debug logs (`console.log`, `System.out.println`) or temporary code
* No unnecessary comments or commented code
* No config/shared files modified without a justified reason in the PR
* **Avoids** `**@Autowired**` **in production code (**`**src/main/java**`**).** Use constructor injection instead.

#### 🔧 Sonar Checks

* The author **confirmed** SonarLint ran locally with no warnings/errors (in self-check)
* Reviewer **checked SonarCloud** analysis:
* No new issues were introduced
* Quality Gate is green
* No critical code smells, vulnerabilities or duplications
* _(Optional)_ Reviewer pulled branch and ran SonarQube if necessary

#### 📝 CHANGELOG.md

* Included **if the change impacts the end user**

➕ For: new features, bug fixes, UI or behavior changes

➖ Skip: refactors, cleanup, tests, comments

✅ Use this format: `[Type] Clear description (Taiga [#XXX], PR [#YYY])`

   📌 Examples:

               `[Added] GET endpoint to retrieve all user's bookmarked challenges (Taiga [#849], PR [#102])`

               `[Fixed] NullPointerException when retrieving empty challenge list (Taiga [#866], PR [#105])`

                `[Changed] AddChallenge endpoint now includes language image (Taiga [#763], PR [#99])`

       ✔️ Use one of the following `[Type]` values:                             
         `[Added]`, `[Changed]`, `[Fixed]`, `[Removed]`, `[Deprecated]`, `[Security]`, `[Docs]`, `[Test]`, `[Chore]`

📚 Required reference:

🔗 Follow the CHANGELOG Update and Semantic Versioning Guide to learn how to edit the file correctly and when to assign a major, minor, or patch version.

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version) 

* * *

### ✅ 3. ⚠️ Additional Checks for Backend Java

* Error handling follows project approach (GlobalExceptionHandler, status codes, error structure)
* No unnecessary custom exceptions
* Custom exceptions are justified in the PR
* Generic exceptions are clear and helpful
* No unused or redundant exception classes remain

* * *

4\. ✍️ PR Author Self-check (to include in every pull request description)
--------------------------------------------------------------------------

Before requesting a review, copy and complete the following checklist in your PR description:

* [ ] I tested my changes locally and verified they work as expected
* [ ] The PR has a clear and focused purpose (only one feature, fix or refactor)
* [ ] Title, description, and changelog (if needed) are filled in correctly
* [ ] There are no leftover merge conflicts or unrelated changes from previous branches
* [ ] All automated checks (like SonarCloud) have passed
* [ ] I responded to all previous review comments and only resolved those I truly addressed
* [ ] I ran SonarLint locally on the modified files and confirmed there are no warnings or errors
