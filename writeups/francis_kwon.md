# Individual Reflection — Francis S. Kwon
**Project:** Encore Concert-Ticketing Queue (`CS-2114-Project-3-Group-17-`)  
**What I Worked On:** `TicketingModel`, `SinglyLinkedQueue`, `FanTicketRequest`, `QueueStatusDTO`, `GOLD` priority queue logic (`enqueueGoldWithPriority`), `Scanner` / `readChoice` input validation, and JUnit tests (`TicketingModelTest`, `SinglyLinkedQueueTest`)

---

## 1. What Changed from the Original Spec & Why
Three main things changed between our initial plan and our final build:
1. **Raising the Ticket Limit in `FanTicketRequest` (`4` $\rightarrow$ `8`):** At first, we hardcoded a 4-ticket max directly inside `FanTicketRequest`. Once we added membership tiers (`CLASSIC`: 4, `SILVER`: 6, `GOLD`: 8), keeping the limit inside the request object didn't make sense. We raised the ceiling in `FanTicketRequest` to 8 and moved the actual tier rules into `TicketingModel.getMaxTicketsForTier(...)` so `FanTicketRequest` stays a simple data class.
2. **Safer Console Input (`Scanner` & `readChoice`):** Early on, typing letters or out-of-range numbers into the menu could crash the program. We added safe `Scanner` parsing and `readChoice` validation in `ConsoleQueueView` and `TicketingController` so bad inputs cleanly display an error message via `view.showError(...)`.
3. **Full `GOLD` Priority in Line:** Originally, `GOLD` members only skipped ahead when the line was completely empty. To hit our stretch goal without breaking `SinglyLinkedQueue`'s standard FIFO rules, I added `enqueueGoldWithPriority(...)` in `TicketingModel`. Now, if a line already exists, incoming `GOLD` fans automatically jump ahead of waiting `SILVER` and `CLASSIC` fans while staying in order behind earlier `GOLD` members.

## 2. What Separation of Concerns Means Now vs. Week 10
In Week 10, separation of concerns mostly just meant organizing files into `model`, `view`, and `controller` folders. Now, after building **Encore** from scratch and modifying it across five deliverables, it means **keeping responsibilities strictly isolated**: `TicketingModel` never touches `System.out` or `Scanner`, `ConsoleQueueView` stores zero queue data and just prints `QueueStatusDTO` snapshots, and `TicketingController` handles user input while catching model exceptions and passing them to `showError(...)`.

## 3. Where Keeping Model and View Apart Paid Off
Keeping the Model completely separate from the console UI paid off huge during testing and when adding new features. Because `TicketingModel` works through clean methods (`enqueueFan`, `stepQueue`, `confirmPurchase`) and notifies observers via `QueueObserver`, we were able to write 28 fast JUnit tests (using a simple `StubObserver`) without having to simulate console typing or capture print statements. Even better, adding `GOLD` mid-queue priority required **zero changes** to `ConsoleQueueView` or `QueueStatusDTO`.

## 4. What Adding the D4/D5 Feature Revealed About Our Design
Adding membership tiers and `GOLD` priority showed both what worked well and what could be cleaner. Storing `namesInLine` (`HashSet`) and `customerTiers` (`HashMap`) inside `TicketingModel` made it easy to block duplicate names and enforce tier limits without touching the UI. However, because `SinglyLinkedQueue` is strictly FIFO, `enqueueGoldWithPriority(...)` had to temporarily dequeue and re-enqueue customers to place a `GOLD` fan ahead of `SILVER`/`CLASSIC` fans. If I redrew our design today, I would store the membership tier directly inside `FanTicketRequest` (or use a dedicated `TierPolicy` helper class) instead of tracking tiers in a separate `HashMap`.

## 5. Where MVC Felt Like Overhead & How We Handled It
For a small console app with five menu options, setting up `QueueObserver`, packaging data into immutable `QueueStatusDTO` snapshots on every change, and routing every prompt through `QueueView` definitely felt like extra boilerplate compared to just printing straight from `TicketingModel`. We kept that overhead manageable by keeping `QueueStatusDTO` super lightweight (just four fields: `frontCustomerName`, `frontPosition`, `queueLength`, and `ticketsRemaining`) and calling `notifyObservers()` in one place at the end of each state-changing method.

## 6. How My GenAI Approach Shifted Across Projects 1, 2, and 3
Across the semester, my use of GenAI shifted from **generating big chunks of code** to **verifying design decisions and catching edge cases**:
* **Project 1:** I asked broad prompts for implementation code, which meant spending more time fixing bugs when pieces didn't fit together.
* **Project 2:** I started narrowing prompts down to individual methods and using AI to brainstorm unit test edge cases alongside my own code.
* **Project 3 (Encore):** I locked down our UML diagram, class responsibilities, and method contracts *before* writing code, used GenAI for targeted tasks (like refining `enqueueGoldWithPriority` so multiple `GOLD` fans stay in FIFO order and double-checking boundary tests in `TicketingModelTest`), and verified everything myself with JUnit (`28/28` passing) and Git pull/merge checks.
