# Individual Reflection — Kathryn J. Dedrick

**Project:** Encore Concert-Ticketing Queue (`CS-2114-Project-3-Group-17-`)

**What I Worked On:** `TicketingModel`, original project formation, stretch goals, FIFO queue logic, and JUnit tests (`TicketingModelTest`, `SinglyLinkedQueueTest`).

## What Changed from the Spec, and Why?

1. **Priority Queues:** In our original specification, we considered making the tiers one long queue. However, following a TA's suggestion, we realized that implementing separate queues checked in order would better accomplish our goal of creating priority queues.
2. **Stretch Goals:** We went through several iterations of our stretch goals, ranging from a gambling-style system to a merchandise preorder section, and eventually moving our priority queue implementation to a stretch goal. One of the most important changes was moving our tier system to the stretch goals as we worked through understanding how a traditional FIFO queue functioned.

## What Does "Separation of Concerns" Mean to You After This Project?

As we progressed through the project, we gradually realized the importance of not having classes attempt to accomplish tasks that belong to other classes. For instance, our view classes are specifically responsible for printing status updates, while our controller classes are responsible for handling input functions. Keeping these responsibilities separate made our code more organized, easier to maintain, and less prone to unintended interactions between components.

## Where Did Keeping the Model and View Apart Pay Off?

It meant we were able to implement our tier system stretch goal much faster than we had implemented our original `SinglyLinkedQueue`. When writing our original test classes, `TicketingModelTest` and `SinglyLinkedQueueTest`, it was especially helpful to have these components separated so we could verify the correct implementation of one before introducing the other.

Once we began implementing the `GOLD`, `SILVER`, and `CLASSIC` queues, maintaining separation from the view became even more important. We could modify our underlying implementation without worrying about inadvertently breaking the view by changing a variable we weren't supposed to or writing a test that violated the view's restrictions.

## What Did Adding Your D4 Feature Reveal About Your Design — and What Would You Draw Differently If You Started Over?

Implementing the tier system revealed that there were cleaner ways to approach its design than our original implementation. Our method was effective, but with additional time, we agreed that we would have benefited from using additional helper classes rather than keeping track of all the tiers and selectively splicing the queues ourselves. This would have helped reduce unnecessary complexity and improve the overall time complexity of our implementation.

## Where Did MVC Feel Like Overhead, and How Did You Handle It?

MVC initially felt like a bit of overhead. There were several gaps in our understanding of how to establish our queues within a functional application, regardless of how small the application was. We had a lot of questions about priority queues versus FIFO queues and what would be reasonable to implement within our time constraints.

As we continued developing our classes and primary functions, however, the structure began to fall into place. We went through a few iterations of how to display the crucial information we needed and eventually settled on our `QueueStatusDTO`, which provided a simple yet effective solution.

## How Did Your Approach to Using GenAI Shift Across All Three Projects? (Draw on Your GenAI Notes from Each Deliverable.)

**Project 1:** GenAI was primarily used to help with functionality I couldn't immediately remember how to implement. I specifically remember asking for help with the shell functionality to create a file-save system for our rock-paper-scissors game. However, the line responsible for executing the save was placed incorrectly, and we ended up without that functionality in our final deliverable. We moved it afterward, and it worked as expected.

**Project 2:** GenAI was used primarily to assist with documentation formatting and to verify that we were addressing all the requirements outlined in the rubric.

**Project 3:** The majority of my GenAI usage was focused on keeping myself organized and on track. For example, I used it to generate a list of the test methods I would need to write for `SinglyLinkedQueueTest` and `TicketingModelTest`. I also used it to create a comprehensive UML document, having it reference the compiled code directly to produce an easy-to-read diagram.