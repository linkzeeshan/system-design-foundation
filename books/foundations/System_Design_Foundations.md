# System Design Foundations
## Book One for beginners and students

**System Design Learning Series | Edition 1.0 | December 2026**

Imagine you are asked to build a library app, a school portal or an online shop. Before choosing a computer or writing code, you need a plan: what people will do, what information must be saved, what might go wrong and how the product can grow. That plan is called system design.

This book teaches the foundation in small steps. You do not need programming experience. Read the illustrated explanations, try the mini activities and finish the final project. Engineers can use the same method to explain a design to a client.

### Learning goals
By the end, you should be able to:
- Explain what makes a software system different from a single screen or program.
- Draw a user journey and a simple architecture diagram.
- Describe servers, APIs, databases, caches, queues and load balancers.
- Explain why apps may slow down, fail or lose data, and suggest a safe response.
- Choose a simple design based on a problem rather than what sounds advanced.

| Chapter | What you will learn |
|---|---|
| 01 | Systems, inputs and outputs |
| 02 | Users, requirements and journeys |
| 03 | Frontend, backend and APIs |
| 04 | Data, databases and storage |
| 05 | Traffic, capacity and scaling |
| 06 | Failure, security and cost |
| 07 | Choosing a design and developing it |
| 08 | Final exercise, quiz and answer key |

### How this series fits together
Book One explains the ideas. The System Design Handbook (Book Two) is a professional engineering reference. The System Design Practitioner Workbook (Book Three) lets a learner practise decisions and guide an AI coding assistant. Start at the level that suits you.

<!-- PAGE -->
# 01 Understand a system

### A school library is a system
A student searches for a book. A librarian checks availability, lends the book and records its return date. The library has people, information, rules and activities. A software system works the same way: it connects parts to achieve a goal.

```text
INPUT              PROCESS                  OUTPUT
Book request   →   Check availability   →   Booking confirmation
                         ↓
                   Save the record
```

| Part | Everyday example | Software example |
|---|---|---|
| Input | A student asks for a book | Search or booking request |
| Process | Librarian checks the shelf | Application checks the database |
| Data | Book list and borrower records | Book and account tables |
| Output | Receipt or due date | Confirmation screen or email |
| Rule | One copy cannot be lent twice at once | Prevent duplicate reservations |

### A screen is not the whole system
A beautiful library search page is useful, but the server must also know whether the book is available, save the booking and prevent someone changing another student's record. Plan the whole journey, including what happens after the screen.

### System design is a plan
It tells us who uses the system, what the parts are, what each part does, how information moves, what can go wrong and how the system is tested. It helps a team agree on the work before writing code.

**Mini activity:** Draw inputs, processing, data and outputs for a school attendance system. Include one rule that protects the accuracy of attendance records.

<!-- PAGE -->
# 02 Learn what people need

### Ask before building
A school may ask for an app to help students borrow books. Does the app lend books automatically? Can teachers borrow too? What happens if the book is already reserved? The answers change the design.

| Question | Library example |
|---|---|
| Who will use it? | Student, teacher, librarian, administrator |
| What should they achieve? | Find and reserve an available book |
| Which actions must work first? | Sign in, search, reserve and return |
| What rules matter? | Loan limits and accurate due dates |
| What should happen if something fails? | Show an understandable error and preserve the record |
| What can wait? | Reading recommendations and rewards |

### Draw a user journey
```text
Sign in → Search → Choose book → Reserve → Collect book
                     ↓
              If not available:
              Show unavailable or waitlist option
```

A user journey is the sequence of things a person does. Make one for each type of user. Describe the normal path and the important exception paths.

### Functional and quality requirements
Functional requirements explain what the system does: a student can reserve a book. Quality requirements explain how well it must do it: searches should respond quickly, and students should never see another student's private records. Agree on measurable targets when planning a real product.

**Mini activity:** Pick a food-ordering app, school portal or sports registration system. Write three required actions, two quality requirements and one feature that can wait.

<!-- PAGE -->
# 03 Meet the app and the server

### Think of a restaurant
The menu is what the customer sees. The waiter carries a request to the kitchen. The kitchen follows recipes and sends back a meal. The inventory list shows what ingredients are available.

```text
Customer's phone: Frontend ⇄ API ⇄ Backend ⇄ Database
                  Request →       ← Response
```

| Term | Meaning | Restaurant analogy |
|---|---|---|
| Frontend | The part you see and use | Menu and order screen |
| Backend | The part that checks rules and does work | Kitchen |
| API | An agreed way to request and return information | Waiter and order slip |
| Database | Organized records | Stock and order records |
| Server | Computer or service that responds to requests | Kitchen's work area |

### One backend can serve different clients
A mobile app and a website may look different, but both can call the same backend API. This helps keep important business rules in one place, so the two versions do not disagree about prices, bookings or permissions.

```text
Website ────┐
Mobile app ─┼→ Shared API → Backend rules → Records
Staff app ──┘
```

The backend must check who is making the request and what they are allowed to do. A screen can hide an admin button, but the server still has to reject unauthorized requests.

**Mini activity:** Draw a system with an online shop, a mobile app and a staff dashboard. Show which part stores the orders and which part checks that an order is valid.

<!-- PAGE -->
# 04 Store information correctly

### Think of a notebook and a filing cabinet
A database keeps information in a form we can search and change. A library might have a Books table, a Students table and a Reservations table. Each book and student has a unique ID, so the system knows exactly which records are connected.

| Book ID | Title | Available copies |
|---|---|---:|
| B01 | Space for Beginners | 2 |
| B02 | How Machines Work | 1 |
| B03 | Stories of the Sea | 0 |

| Reservation ID | Book ID | Student ID |
|---|---|---|
| R01 | B02 | S07 |
| R02 | B01 | S03 |

### One correct source of information
Suppose two students reserve the last copy at once. The backend must make a reliable check and update the record in a safe transaction. A transaction keeps related changes together so that the system does not accept two bookings for one copy.

### Different information needs different storage
| Kind | Store it in | Example |
|---|---|---|
| Structured records | Relational database | Users, loans, payments |
| Large files | Object or file storage | Book covers, videos |
| Frequently read copies | Cache, when useful | Popular book list |
| Fast text discovery | Search index, when needed | Search book titles |

An index is like the index at the back of a textbook. It helps locate information quickly. A cache is like keeping frequently used items on the desk. The original record still decides what is true.

**Mini activity:** Design three simple tables for a sports club registration app. Identify the unique ID in each and a rule that stops duplicate registrations.

<!-- PAGE -->
# 05 Help the system grow

### More users do not always mean more servers
A school with 1,000 students may only have 20 students using the website at the same time. A system's workload depends on how much people do, how long tasks take and how many requests arrive together.

If 1,000 active users each make 30 requests a day, the system receives 30,000 requests that day. Spread evenly, that is about 0.35 requests per second. If many arrive together, the busy period may be much heavier. Measure the busiest period rather than guessing from account count.

### Four tools for a busy system
| Tool | Everyday example | What it does |
|---|---|---|
| Load balancer | Person directing customers to open counters | Sends requests to healthy servers |
| Cache | Popular books kept near the desk | Answers repeat reads quickly |
| Queue | Restaurant order tickets | Stores work until workers are ready |
| Worker | Kitchen staff | Handles background jobs |

```text
                 ┌→ Server A ─┐
Users → Balancer ┤            ├→ Database
                 └→ Server B ─┘

Request → Queue → Worker → Completed job
```

Scaling up means making one computer stronger. Scaling out means using more computers to share work. Both cost money and both have limits. Optimize the slowest part first; more web servers will not fix a struggling database.

**Mini activity:** A school releases exam results at 9 a.m. Thousands of students visit at once. Which tool could help with repeated reads? Which tool might help distribute web traffic? What should the team measure before buying resources?

<!-- PAGE -->
# 06 Keep the system safe and affordable

### Plan for ordinary problems
A restaurant's payment terminal may go offline, or the kitchen may be busy. A good ordering system does not lose the order or charge the customer twice. It saves necessary information and lets staff or the customer check status later.

| Problem | Safe design response |
|---|---|
| A request is sent twice | Use a unique request key to avoid the same action twice. |
| A service is temporarily slow | Set a timeout; retry only safe requests with limits. |
| A worker is unavailable | Keep durable work waiting and show its status. |
| The database is damaged | Restore a tested backup and verify what was recovered. |
| Too many requests arrive | Limit requests or queue eligible work; protect important actions. |
| Someone requests another user's data | Check identity and permission on the server; reject it. |

### Security is part of the design
A login identifies a user; a password or other proof helps verify that identity. Permissions control what the person may do. Use secure sign-in, give people only the access they need, protect private information and never put passwords or secret keys in program files.

### Spend money when it solves a problem
A small shop does not need a stadium-sized building on its first day. The same applies to software. Pay for enough capacity to meet the agreed needs, record actual costs, and increase resources when measurements show a reason. Count the people who maintain the software as well as server costs.

**Mini activity:** A checkout button is pressed twice during slow internet. Write one rule to prevent duplicate payment. Name two things the team should check after a power outage.

<!-- PAGE -->
# 07 Choose a simple design

### A building with organized rooms
A single app can contain separate rooms for users, products, payments and reports. Each room has a purpose. This is similar to a modular monolith: one deployable application with well-defined internal modules.

```text
┌────── One application ───────┐
│ Accounts  Catalog  Orders    │
│ Payments  Reports            │
└───────────────┬──────────────┘
                ↓
        Shared database server
```

A microservices design can put some rooms in different buildings. It can help teams release or scale parts separately, but it makes communication, security and troubleshooting more difficult. Start with separate rooms, and add separate buildings only if there is a real need.

### The eight steps used by architects
1. Understand the problem and people.
2. Draw the user journeys.
3. Decide the important rules and service targets.
4. Estimate usage, data and cost.
5. Choose and draw the simplest suitable architecture.
6. Make a small working version on a local computer.
7. Test normal use, heavy traffic, mistakes and failures.
8. Deploy safely, monitor usage and improve using results.

This is the central method for any software project. The choices may change from a library to a shopping app, but the thinking process stays the same.

**Mini activity:** A local school wants a portal for attendance, class announcements and assignments. Explain why separate modules in a single app may be a reasonable starting point. Name one reason the school might later need a separate service.

<!-- PAGE -->
# 08 Final exercise and quiz

### Design a simple appointment booking app
A clinic or tutoring center wants customers to see available times, reserve a slot and receive a confirmation. Staff manage the schedule. Use pretend data only.

Produce five things on paper:
- A list of customers, staff and administrator roles; write what each can do.
- A user journey from selecting a slot to confirming it, including when it is unavailable.
- A diagram with frontend, API, backend and database.
- A list of records to save, one rule against duplicate bookings and one privacy rule.
- A plan to test the normal journey, two people choosing the same slot, and a notification failure.

### Quick quiz
1. What are the four basic ideas in an input-process-data-output system?
2. What is the difference between a frontend and a backend?
3. Why does a system sometimes need a database transaction?
4. What is the difference between registered users and requests per second?
5. When does a queue help?
6. Why should an app not always begin with microservices?
7. What is the difference between identity and permission?
8. What does a backup test prove?

### Answer key
1. The user supplies information, the system does work, saves or reads records and returns a result.
2. The frontend is what the person uses; the backend performs rules and data operations.
3. Related updates must stay correct together, for example reserving the last available slot.
4. A registered user is an account; RPS measures incoming actions per second.
5. When work can wait or arrives in bursts, a durable queue holds it for workers.
6. Extra separate services add communication and operational work; choose based on need.
7. Identity proves who someone is; permission decides what that person can access.
8. It proves whether records can actually be restored under the tested conditions.

### Next step
Move to the professional System Design Handbook and practical workbook. Use the same appointment example to write requirements, estimate traffic and choose a stack.
