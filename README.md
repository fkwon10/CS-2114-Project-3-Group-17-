# CS-2114-Project-3-Group-17- — Encore Concert Ticketing Queue

**Team Members:** Francis Kwon, Kathryn Dedrick, Rafik Khismatov, Sebastian Pacheco  
**Repository:** https://github.com/fkwon10/CS-2114-Project-3-Group-17-

Encore is an object-oriented Java concert ticketing queue management system built with a strict Model-View-Controller (MVC) and push-based Observer architecture (`QueueObserver` + immutable `QueueStatusDTO`).

---

## How to Compile and Run

### Compile the Application and Tests
From the project root directory (`CS-2114-Project-3-Group-17-`), compile all source and test files into `bin/` using JUnit 4 (`lib/junit-4.13.2.jar` and `lib/hamcrest-core-1.3.jar`):

```bash
mkdir -p bin
javac -cp "lib/junit-4.13.2.jar:lib/hamcrest-core-1.3.jar" -d bin src/encore/*.java src/encore/model/*.java src/encore/view/*.java src/encore/controller/*.java
```

### Run the Interactive Console Application
```bash
java -cp bin encore.Main
```

### Run the JUnit 4 Test Suite (28/28 Passing)
```bash
java -cp "bin:lib/junit-4.13.2.jar:lib/hamcrest-core-1.3.jar" org.junit.runner.JUnitCore encore.model.SinglyLinkedQueueTest encore.model.TicketingModelTest encore.model.FanTicketRequestTest
```

---

## What We Built & System Architecture

### 1. MVP Core + Membership Tiers (`GOLD`, `SILVER`, `CLASSIC`)
- **MVP Core System:** A Java concert-ticketing queue built on a custom generic `SinglyLinkedQueue<FanTicketRequest>` with full MVC separation (`TicketingModel`, `TicketingController`, `ConsoleQueueView`) and push-based updates (`QueueObserver` + immutable `QueueStatusDTO`). Supports joining the line, duplicate-name blocking (`HashSet`), advancing customers to the active checkout window, full/partial purchase confirmation, transaction cancellation, and real-time inventory tracking.
- **Membership Tiers (D4 Change Feature):** Added `GOLD`, `SILVER`, and `CLASSIC` membership tiers (`HashMap<String, String> customerTiers`) enforcing tier-specific ticket limits (`CLASSIC`: 1–4 tickets, `SILVER`: 1–6 tickets, `GOLD`: 1–8 tickets) and instant VIP fast-track straight to the checkout window when the window is free and the line is empty.

### 2. Stretch Goals: Reached vs. Dropped
- **Reached — `GOLD` Mid-Queue Priority Insertion (`enqueueGoldWithPriority`):** Upgraded `GOLD` from an empty-line-only fast-track into a full priority tier. When a line already exists, incoming `GOLD` members automatically jump ahead of all waiting `SILVER` and `CLASSIC` fans while preserving strict FIFO order behind earlier `GOLD` members—without altering `SinglyLinkedQueue`'s generic FIFO contract (verified by `testGoldMidQueuePriorityInsertion` and `testGoldPriorityWhenOthersWaiting`, 28/28 tests passing).
- **Dropped — Merch Pre-Orders, Seat Upgrade Roulette & File Persistence (CSV/JSON):** Explicitly scoped out so `QueueStatusDTO` remains lightweight and console/JUnit behavior remains deterministic.

### 3. System Architecture
```text
Main.java (Wires Model, View, Observer & Controller)
 ├── View (encore.view): ConsoleQueueView (implements QueueView, QueueObserver)
 │    └── Renders immutable QueueStatusDTO snapshots, reads Scanner input, holds ZERO state
 ├── Controller (encore.controller): TicketingController
 │    └── Parses menu/tier input, delegates commands to Model, routes exceptions to showError()
 └── Model (encore.model): TicketingModel
      ├── SinglyLinkedQueue<FanTicketRequest> + QueueNode<T> (custom generic FIFO structure)
      ├── HashSet<String> namesInLine (duplicate prevention) & HashMap<String, String> customerTiers
      ├── enqueueGoldWithPriority() (places GOLD ahead of SILVER/CLASSIC while preserving GOLD FIFO)
      └── notifyObservers() -> builds immutable QueueStatusDTO snapshots
```

### 4. What Changed from the Original Spec & Why
- **Raised `FanTicketRequest` Ceiling (`4` -> `8`):** Originally hardcoded to a 4-ticket max for the MVP; raised to 8 so `FanTicketRequest` remains a pure data object while `TicketingModel.getMaxTicketsForTier(...)` enforces tier-specific caps (`4`, `6`, `8`).
- **Added `Scanner` Input Loop & `readChoice` Validation:** Added safe console parsing in `ConsoleQueueView` and `TicketingController` so non-numeric or out-of-range inputs trigger `view.showError(...)` instead of crashing.
- **Single Queue + `customerTiers` Map + `enqueueGoldWithPriority` Instead of Three Queues:** Kept `SinglyLinkedQueue` strictly FIFO and left `stepQueue()` and `ConsoleQueueView` untouched by handling tier lookups and `GOLD` mid-queue priority insertion inside `TicketingModel`.
- **Did the Change Cross the Model/View Line?** No—`ConsoleQueueView` holds zero model state and knows nothing about tier limits, `HashMap` storage, or priority ordering.

---

## Individual Reflections (`writeups/`)
Each team member's individual 1/2–1 page final reflection is stored in the `writeups/` folder:
- `writeups/francis_kwon.md` — Francis S. Kwon
- `writeups/kathryn_dedrick.md` — Kathryn Dedrick
- `writeups/rafik_khismatov.md` — Rafik Khismatov
- `writeups/sebastian_pacheco.md` — Sebastian Pacheco

---

## 3-Minute Demo Walkthrough
- **0:00 – 0:35 (Architecture & MVC Separation):** Run `encore.Main` (initialized with 10 tickets) and show our `encore.model`, `encore.view`, and `encore.controller` packages, highlighting that `ConsoleQueueView` holds zero model state and updates via `QueueStatusDTO`.
- **0:35 – 1:25 (Membership Tiers & `GOLD` Priority Queue):** Join Alice as **GOLD** for 6 tickets—demonstrate her 8-ticket limit and instant VIP fast-track straight to checkout, then confirm her purchase (4 tickets left). Join Bob as **SILVER** (5 tickets) and Charlie as **CLASSIC** (3 tickets), then join Dana as **GOLD** (2 tickets) to demonstrate `GOLD` mid-queue priority insertion jumping ahead of Bob and Charlie.
- **1:25 – 2:10 (Bad-Input Survival & Checkout Flow):** Enter invalid inputs—`CLASSIC` requesting 5 tickets (exceeds 4-ticket cap), invalid tier `PLATINUM`, duplicate username `Bob`, and non-numeric menu input `abc`—showing clean error messages with zero crashes, followed by full and partial-stock checkout confirmation.
- **2:10 – 3:00 (JUnit 4 Model Tests & Reflection):** Run `SinglyLinkedQueueTest`, `TicketingModelTest`, and `FanTicketRequestTest` in VS Code's Test Runner, showing all 28 model-isolated tests passing (`GOLD` mid-queue priority insertion, tier bounds, and interleaved FIFO queue ordering).

---

## Attribution & GenAI Note

| File / Class | Contributors | Role / Contribution (Wrote, Revised, Reviewed, Tested, GenAI-Assisted) |
| :--- | :--- | :--- |
| `Main.java` | Francis Kwon | Wrote the entry-point wiring Model, View, and Controller for application execution; revised package imports. |
| `QueueNode.java` | Francis Kwon | Wrote node implementation with generic data holder and `next` pointer reference. |
| `QueueObserver.java` | Francis Kwon | Defined decoupled observer interface contract (`update` and `showError`) for push notifications. |
| `QueueStatusDTO.java` | Francis Kwon | Wrote immutable DTO class carrying metrics across Model/View boundary. |
| `SinglyLinkedQueue.java` | Francis Kwon | Wrote custom singly linked FIFO queue; implemented head/tail pointer mechanics and O(1) operations. |
| `TicketingModel.java` | Kathryn Dedrick, Francis Kwon | Kathryn wrote core ticketing methods to validate the service view model; Francis implemented `GOLD` / `SILVER` / `CLASSIC` membership tier perks, validation, and `enqueueGoldWithPriority` mid-queue priority insertion. |
| `FanTicketRequest.java` | Rafik Khismatov, Francis Kwon | Rafik wrote immutable request record storing a fan's name, ticket quantity, and join timestamp with constructor validation, `equals` / `hashCode`, and `toString`; Francis updated quantity ceiling to `8` for `GOLD` tier support. |
| `QueueView.java` | Rafik Khismatov, Francis Kwon | Rafik defined view interface contract for menu, input prompts, checkout decisions, receipts, and sold-out notices using only primitives and `String`s; Francis added `showStatus` and `promptMembershipTier`. GenAI-assisted. |
| `ConsoleQueueView.java` | Sebastian Pacheco, Francis Kwon | Sebastian wrote console-based view implementation to display menus, queue status, receipts, and error messages with input validation; Francis added `promptMembershipTier`. |
| `TicketingController.java` | Sebastian Pacheco, Francis Kwon | Sebastian wrote controller to coordinate user interactions between the view and model; Francis aligned method signatures to `QueueView` and wired membership tier routing. GenAI-assisted. |
| `SinglyLinkedQueueTest.java` | Kathryn Dedrick, Francis Kwon | Kathryn wrote test cases for `SinglyLinkedQueue` to assert all functions work without print statements or a view; Francis added `testInterleavedEnqueueDequeueOrder`. |
| `TicketingModelTest.java` | Kathryn Dedrick, Francis Kwon, Rafik Khismatov | Kathryn wrote test cases for `TicketingModel` to assert all functions work without print statements or a view; Francis added `GOLD` / `SILVER` / `CLASSIC` tier normal, bad-input, and `GOLD` mid-queue priority insertion tests (`testGoldMidQueuePriorityInsertion`, `testGoldPriorityWhenOthersWaiting`) (GenAI-assisted); Rafik added tests to cover bad inputs. |
| `FanTicketRequestTest.java` | Rafik Khismatov | Rafik wrote unit test cases for `FanTicketRequest` to validate request creation, field getters, equality, and invalid input handling. |

### GenAI Usage Note
GenAI was used to audit our README, slides, and test coverage against the final deliverable rubric. Group members also used GenAI as a refinement and verification tool when resolving package/classpath issues, aligning `QueueView` and `TicketingController` signatures, refining `enqueueGoldWithPriority` to preserve FIFO ordering among multiple `GOLD` members without altering `SinglyLinkedQueue`, and verifying boundary JUnit 4 tests (`testGoldMidQueuePriorityInsertion`, `testGoldPriorityWhenOthersWaiting`, interleaved queue ordering, and tier bounds). All generated suggestions and tests were reviewed, executed, and verified by the team.
