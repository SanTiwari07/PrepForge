<p align="center">
  <a href="https://www.prepforge.duckdns.org/"><img src="docs/media/banner.webp" alt="PrepForge. Be ready for the question you have never seen. Interview preparation for a first software job. Free to learn, anywhere." width="100%"></a>
</p>

<h1 align="center">PrepForge</h1>

<p align="center">
  <b>Interview preparation for a first software job, free to learn in any country.</b><br>
  One daily plan takes you from raw to ready, and a score shows the evidence.
</p>

<p align="center">
  <a href="https://www.prepforge.duckdns.org/"><img alt="Open PrepForge" src="https://img.shields.io/badge/Open_PrepForge-no_account_needed-f0b64c?style=for-the-badge&labelColor=0b3b3c"></a>
</p>

<p align="center">
  <a href="#watch-the-demo">Watch the demo</a> ·
  <a href="#try-it-now">Try it now</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#what-is-inside">What is inside</a> ·
  <a href="#plans-and-prices">Prices</a> ·
  <a href="#built-for-every-country">Worldwide</a> ·
  <a href="#business-model">Business model</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#run-it-yourself">Run it yourself</a>
</p>

| 180 | 1,235 | 417 | 120 | 125 |
|:---:|:---:|:---:|:---:|:---:|
| [lessons](https://www.prepforge.duckdns.org/learn), all free | [questions](https://www.prepforge.duckdns.org/practice/mcq), each explained | [coding problems](https://www.prepforge.duckdns.org/problems), 279 with our own walkthroughs | [SQL exercises](https://www.prepforge.duckdns.org/sql/lab), graded in the browser | [drills](https://www.prepforge.duckdns.org/practice/patterns) in spotting the right method |

## Watch the demo

<p align="center"><a href="https://www.youtube.com/watch?v=He8rLUFLYL0"><img src="docs/media/demo-video.jpg" alt="Watch the PrepForge demo on YouTube, 1 minute 58 seconds. PrepForge on a laptop and two phones." width="820"></a></p>

<p align="center"><sub>Opens on YouTube. Prices in the video are planned; see <a href="#plans-and-prices">Plans and prices</a>.</sub></p>

## Try it now

**This query looks right. It isn't.** The task is to list everyone with their manager. The company has 10 people.

```sql
SELECT e.name, m.name
FROM employees e
JOIN employees m
  ON e.manager_id = m.id;
```

It returns only 7 rows. Can you fix it? Open one hint at a time.

<details>
<summary><b>Hint 1</b></summary>
<br>

Three people are missing: Asha, Nina and Tara. What do they have in common?

</details>

<details>
<summary><b>Hint 2</b></summary>
<br>

None of them has a manager. Which kind of join keeps rows that have no match?

</details>

<details>
<summary><b>Show the answer</b></summary>
<br>

<img src="docs/media/deck/sql.webp" alt="Seven of ten people came back. Asha, Nina and Tara have no manager, so JOIN dropped them. The fix is one word: LEFT JOIN." width="100%">

The fix is one word: **`LEFT JOIN`**. PrepForge runs your query in the browser, shows who is missing, then checks it again on two hidden sets of data.

**[Fix it in the live app →](https://www.prepforge.duckdns.org/sql/exercises/sql-manager-names)**

</details>

### Four quick questions

Real questions from the app. Pick your answer before you open each one.

<details>
<summary><b>Operating systems:</b> a program calls <code>fork()</code> three times in a row. How many processes exist afterwards?<br>&emsp;A) 3 &nbsp; B) 4 &nbsp; C) 6 &nbsp; D) 8</summary>
<br>

**D) 8.** Each fork doubles the number of processes: 2³ = 8. → [Open the lesson](https://www.prepforge.duckdns.org/learn/os/os.processes-threads)

</details>

<details>
<summary><b>Networks:</b> a laptop shows the address <code>169.254.17.3</code> and cannot reach anything. What is the most likely cause?<br>&emsp;A) DNS is down &nbsp; B) No reply from DHCP &nbsp; C) It is using IPv6 &nbsp; D) The internet provider chose that address</summary>
<br>

**B) No reply from DHCP.** The laptop gave itself a link-local address. Check the link, the VLAN, the DHCP server or relay, and whether it has run out of addresses. → [Open the lesson](https://www.prepforge.duckdns.org/learn/cn/cn.arp-icmp-dhcp)

</details>

<details>
<summary><b>Java:</b> when does a default <code>HashMap</code> first grow beyond 16 buckets?<br>&emsp;A) At the 17th entry &nbsp; B) At the 13th entry &nbsp; C) When a bucket holds 8 entries &nbsp; D) Never</summary>
<br>

**B) At the 13th entry.** The limit is 16 × 0.75 = 12, so going past 12 doubles the table to 32. → [Open the lesson](https://www.prepforge.duckdns.org/learn/oop-java/java.collections-internals)

</details>

<details>
<summary><b>Databases:</b> you count open orders twice in one transaction. In between, someone adds an order and commits, so your count changes. What is this called?<br>&emsp;A) Dirty read &nbsp; B) Lost update &nbsp; C) Phantom read &nbsp; D) Non-repeatable read</summary>
<br>

**C) Phantom read.** A new row appeared in a repeated query. A non-repeatable read is when the same row changes. → [Open the lesson](https://www.prepforge.duckdns.org/learn/dbms/dbms.isolation-concurrency)

</details>

## The problem

<p align="center"><img src="docs/media/deck/problem.webp" alt="Big tech hires 35 graduates for every 100 it hired in 2019. 7.0% of recent US computer science graduates are unemployed, against 4.2% for all subjects. 30% of Vietnam's technology graduates met what employers asked for in 2023." width="100%"></p>

- **Fewer doors are open.** Twelve large technology companies hire about **35 graduates for every 100** they hired in 2019 ([SignalFire, 2026](https://www.signalfire.com/blog/signalfire-state-of-talent-report-2026)).
- **A computer science degree is not enough.** **7.0%** of recent US computer science graduates are unemployed. Across all subjects it is 4.2% ([New York Fed, 2024 data](https://www.newyorkfed.org/research/college-labor-market#--:explore:outcomes-by-major)).
- **Skills don't match the job.** In Vietnam, for example, only **30%** of technology graduates met what employers asked for in 2023 ([TopDev, via VnEconomy](https://en.vneconomy.vn/vietnam-forecast-to-be-short-of-150-000-tech-workers-annually.htm)).

## Why studying harder is not enough

**Recognising an answer is not the same as finding one.** So PrepForge gives credit only for what you can do yourself.

<p align="center"><img src="docs/media/deck/credit.webp" alt="The copy: 15% credit when you solve it after seeing the answer. The forged key: 100% credit when you solve it alone." width="100%"></p>

| What you did | Credit | |
|---|---:|---|
| Read the lesson | **0%** | `░░░░░░░░░░░░░░░░░░░░` |
| Solved it after seeing the answer | **15%** | `███░░░░░░░░░░░░░░░░░` |
| Solved it with two hints | **70%** | `██████████████░░░░░░` |
| Solved it alone | **100%** | `████████████████████` |

These are the values in the [scoring code](src/engine/mastery.ts) for coding problems. Across [242 studies](https://www.frontiersin.org/articles/10.3389/feduc.2021.581216/full), mostly of factual recall, practice testing and spaced practice were the most effective of ten learning techniques. PrepForge is built on both.

## How it works

<p align="center"><img src="docs/media/deck/steps.webp" alt="One daily plan takes a learner from raw to ready: learn, practise, test, revise, prove." width="100%"></p>

| Step | What happens | Open it |
|---|---|---|
| **1. Learn** | Short lessons, each with questions | [Lessons](https://www.prepforge.duckdns.org/learn) |
| **2. Practise** | New problems, where hints cost credit | [Problems](https://www.prepforge.duckdns.org/problems) |
| **3. Test** | Timed, like the real assessment | [Timed tests](https://www.prepforge.duckdns.org/oa) |
| **4. Revise** | What you missed comes back in time | [Revision](https://www.prepforge.duckdns.org/revision) |
| **5. Prove** | A score that shows its evidence | [Readiness](https://www.prepforge.duckdns.org/analytics) |

- **It fits the day you have.** Set anything from 45 minutes to 5 hours, and every task comes with a reason.
- **It finds the weak spots.** Wrong first answers and hints used shape the next plan.
- **It brings back what is fading.** Missed questions return just as they are likely to be forgotten.
- **It shows its evidence.** Nine skills are scored. With fewer than five results, there is no score.

```mermaid
flowchart LR
  A["Time you have today"] --> P["Today's plan"]
  P --> L["Learn"] --> T["Practise and test"]
  T --> R{"First answer right,<br>without hints?"}
  R -- Yes --> S["Readiness evidence"]
  R -- No --> W["Weak spots and revision"]
  W --> P
  S --> P
```

### See the real app

Click any recording to open that screen and try it yourself.

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/learn/dsa/dsa.sliding-window"><img src="docs/media/lesson.gif" alt="A sliding window lesson, then a question. After a wrong answer the app explains why each option is right or wrong." width="100%"></a><br>
<b>Learn.</b> A short lesson, then a question that explains every option
</td>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/plan"><img src="docs/media/plan.gif" alt="The dashboard shows today's plan, topics due for revision, and readiness scores with the evidence behind each one." width="100%"></a><br>
<b>Plan.</b> Today's tasks, each with a reason, and your readiness
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/sql/exercises/sql-manager-names"><img src="docs/media/sql.gif" alt="A wrong SQL query returns 7 rows instead of 10. After changing JOIN to LEFT JOIN it passes on every dataset." width="100%"></a><br>
<b>Practise.</b> A wrong SQL query, caught and fixed
</td>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/oa"><img src="docs/media/test.gif" alt="A timed test of 15 questions. The clock counts down while answers are saved and the question grid fills in." width="100%"></a><br>
<b>Test.</b> A timed test with a clock, saved as you go
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/revision"><img src="docs/media/mobile.gif" alt="Three phones: today's plan, answering a question with an explanation, and a revision session." width="100%"></a><br>
<b>Revise.</b> The same app on a phone
</td>
<td width="50%" align="center" valign="top">
<a href="https://www.prepforge.duckdns.org/tools/bplus"><img src="docs/media/tree.gif" alt="Adding keys to a B+ tree makes it split into two levels." width="100%"></a><br>
<b>Explore.</b> A B+ tree that splits as you add keys
</td>
</tr>
</table>

<sub>Real recordings. The learner and all progress shown are sample data.</sub>

## What is inside

<p align="center"><a href="https://www.prepforge.duckdns.org/learn"><img src="docs/media/deck/built.webp" alt="It works today, and everything in it is free. 180 lessons, 417 coding problems, 1,235 questions with explanations and 120 SQL exercises." width="100%"></a></p>

**Ten subjects, 180 lessons.** Open a subject and jump straight into any lesson.

<details>
<summary><b>Data structures and algorithms</b> · 40 lessons</summary>
<br>

[Complexity Analysis](https://www.prepforge.duckdns.org/learn/dsa/dsa.complexity) · [C++ STL and Java Collections](https://www.prepforge.duckdns.org/learn/dsa/dsa.stl-collections) · [Arrays and Strings](https://www.prepforge.duckdns.org/learn/dsa/dsa.arrays-strings) · [Hash Maps and Sets](https://www.prepforge.duckdns.org/learn/dsa/dsa.hashing) · [Two Pointers](https://www.prepforge.duckdns.org/learn/dsa/dsa.two-pointers) · [Sliding Window](https://www.prepforge.duckdns.org/learn/dsa/dsa.sliding-window) · [Prefix Sums and Difference Arrays](https://www.prepforge.duckdns.org/learn/dsa/dsa.prefix-sums) · [Kadane's Algorithm](https://www.prepforge.duckdns.org/learn/dsa/dsa.kadane) · [Binary Search](https://www.prepforge.duckdns.org/learn/dsa/dsa.binary-search) · [Stacks and Queues](https://www.prepforge.duckdns.org/learn/dsa/dsa.stacks-queues) · [Monotonic Stack and Queue](https://www.prepforge.duckdns.org/learn/dsa/dsa.monotonic-stack-queue) · [Linked Lists](https://www.prepforge.duckdns.org/learn/dsa/dsa.linked-lists) · [Fast and Slow Pointers](https://www.prepforge.duckdns.org/learn/dsa/dsa.fast-slow-pointers) · [Recursion](https://www.prepforge.duckdns.org/learn/dsa/dsa.recursion) · [Binary Trees](https://www.prepforge.duckdns.org/learn/dsa/dsa.binary-trees) · [Binary Search Trees](https://www.prepforge.duckdns.org/learn/dsa/dsa.bst) · [Heaps and Priority Queues](https://www.prepforge.duckdns.org/learn/dsa/dsa.heaps) · [Backtracking](https://www.prepforge.duckdns.org/learn/dsa/dsa.backtracking) · [Intervals](https://www.prepforge.duckdns.org/learn/dsa/dsa.intervals) · [Greedy Algorithms](https://www.prepforge.duckdns.org/learn/dsa/dsa.greedy) · [Graphs: BFS and DFS](https://www.prepforge.duckdns.org/learn/dsa/dsa.graphs) · [Topological Sort](https://www.prepforge.duckdns.org/learn/dsa/dsa.topological-sort) · [Disjoint Set Union](https://www.prepforge.duckdns.org/learn/dsa/dsa.dsu) · [Shortest Paths](https://www.prepforge.duckdns.org/learn/dsa/dsa.shortest-paths) · [Minimum Spanning Trees](https://www.prepforge.duckdns.org/learn/dsa/dsa.mst) · [Dynamic Programming I (1-D)](https://www.prepforge.duckdns.org/learn/dsa/dsa.dp-1d) · [Dynamic Programming II (2-D)](https://www.prepforge.duckdns.org/learn/dsa/dsa.dp-2d) · [Tries](https://www.prepforge.duckdns.org/learn/dsa/dsa.tries) · [Bit Manipulation](https://www.prepforge.duckdns.org/learn/dsa/dsa.bit-manipulation) · [Matrix Problems](https://www.prepforge.duckdns.org/learn/dsa/dsa.matrix) · [Sorting](https://www.prepforge.duckdns.org/learn/dsa/dsa.sorting) · [Divide and Conquer](https://www.prepforge.duckdns.org/learn/dsa/dsa.divide-conquer) · [Design Data Structures](https://www.prepforge.duckdns.org/learn/dsa/dsa.design-ds) · [Math for Interviews](https://www.prepforge.duckdns.org/learn/dsa/dsa.math) · [Implementation and Simulation](https://www.prepforge.duckdns.org/learn/dsa/dsa.implementation) · [Fenwick and Segment Trees](https://www.prepforge.duckdns.org/learn/dsa/dsa.fenwick-segment) · [Dynamic Programming III](https://www.prepforge.duckdns.org/learn/dsa/dsa.dp-advanced) · [Advanced Graphs](https://www.prepforge.duckdns.org/learn/dsa/dsa.advanced-graphs) · [String Matching](https://www.prepforge.duckdns.org/learn/dsa/dsa.string-matching) · [Advanced Patterns](https://www.prepforge.duckdns.org/learn/dsa/dsa.advanced-patterns)

</details>

<details>
<summary><b>System design</b> · 32 lessons</summary>
<br>

[Requirements and Scoping](https://www.prepforge.duckdns.org/learn/system-design/sd.requirements) · [Back-of-the-Envelope Estimation](https://www.prepforge.duckdns.org/learn/system-design/sd.estimation) · [Latency, Throughput and Availability](https://www.prepforge.duckdns.org/learn/system-design/sd.latency-throughput-availability) · [Scalability](https://www.prepforge.duckdns.org/learn/system-design/sd.scalability) · [Load Balancing](https://www.prepforge.duckdns.org/learn/system-design/sd.load-balancing) · [Caching](https://www.prepforge.duckdns.org/learn/system-design/sd.caching) · [Choosing and Modelling Databases](https://www.prepforge.duckdns.org/learn/system-design/sd.databases) · [Replication, Sharding and Consistent Hashing](https://www.prepforge.duckdns.org/learn/system-design/sd.replication-sharding) · [Consistency and CAP](https://www.prepforge.duckdns.org/learn/system-design/sd.consistency-cap) · [Queues and Event-Driven Architecture](https://www.prepforge.duckdns.org/learn/system-design/sd.messaging) · [Rate Limiting](https://www.prepforge.duckdns.org/learn/system-design/sd.rate-limiting) · [API Design](https://www.prepforge.duckdns.org/learn/system-design/sd.api-design) · [Authentication and Authorisation](https://www.prepforge.duckdns.org/learn/system-design/sd.auth) · [Observability](https://www.prepforge.duckdns.org/learn/system-design/sd.observability) · [Fault Tolerance](https://www.prepforge.duckdns.org/learn/system-design/sd.fault-tolerance) · [Distributed Systems Fundamentals](https://www.prepforge.duckdns.org/learn/system-design/sd.distributed-fundamentals) · [Case Study: URL Shortener](https://www.prepforge.duckdns.org/learn/system-design/sd.case-url-shortener) · [Case Study: Rate Limiter](https://www.prepforge.duckdns.org/learn/system-design/sd.case-rate-limiter) · [Case Study: Pastebin](https://www.prepforge.duckdns.org/learn/system-design/sd.case-pastebin) · [Case Study: Notification Service](https://www.prepforge.duckdns.org/learn/system-design/sd.case-notification) · [Case Study: File Storage Service](https://www.prepforge.duckdns.org/learn/system-design/sd.case-file-storage) · [Case Study: Chat Application](https://www.prepforge.duckdns.org/learn/system-design/sd.case-chat) · [Case Study: News Feed](https://www.prepforge.duckdns.org/learn/system-design/sd.case-news-feed) · [Case Study: API Gateway](https://www.prepforge.duckdns.org/learn/system-design/sd.case-api-gateway) · [Case Study: Logging and Monitoring](https://www.prepforge.duckdns.org/learn/system-design/sd.case-logging) · [Case Study: Basic Video Streaming](https://www.prepforge.duckdns.org/learn/system-design/sd.case-video) · [LLD Practice: Parking Lot](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-parking-lot) · [LLD Practice: Library Management](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-library) · [LLD Practice: Vending Machine (State Pattern)](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-vending-machine) · [LLD Practice: Elevator System](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-elevator) · [LLD Practice: Rate Limiter Class](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-rate-limiter) · [LLD Practice: Snake and Ladder](https://www.prepforge.duckdns.org/learn/system-design/sd.lld-snake-ladder)

</details>

<details>
<summary><b>Computer networks</b> · 17 lessons</summary>
<br>

[OSI and TCP/IP Models](https://www.prepforge.duckdns.org/learn/cn/cn.models) · [Ethernet, MAC and Switching](https://www.prepforge.duckdns.org/learn/cn/cn.ethernet-mac) · [IP Addressing and Subnetting](https://www.prepforge.duckdns.org/learn/cn/cn.ip-subnetting) · [ARP, ICMP and DHCP](https://www.prepforge.duckdns.org/learn/cn/cn.arp-icmp-dhcp) · [Routing](https://www.prepforge.duckdns.org/learn/cn/cn.routing-switching) · [TCP vs UDP](https://www.prepforge.duckdns.org/learn/cn/cn.tcp-udp) · [TCP Connection Lifecycle](https://www.prepforge.duckdns.org/learn/cn/cn.tcp-lifecycle) · [Flow and Congestion Control](https://www.prepforge.duckdns.org/learn/cn/cn.flow-congestion) · [DNS](https://www.prepforge.duckdns.org/learn/cn/cn.dns) · [HTTP](https://www.prepforge.duckdns.org/learn/cn/cn.http) · [TLS and HTTPS](https://www.prepforge.duckdns.org/learn/cn/cn.tls-https) · [Cookies, Sessions and Auth Basics](https://www.prepforge.duckdns.org/learn/cn/cn.sessions-auth) · [REST and Application Protocols](https://www.prepforge.duckdns.org/learn/cn/cn.rest-protocols) · [Proxies and Load Balancers](https://www.prepforge.duckdns.org/learn/cn/cn.proxies-lb) · [NAT and Firewalls](https://www.prepforge.duckdns.org/learn/cn/cn.nat-firewalls) · [Sockets](https://www.prepforge.duckdns.org/learn/cn/cn.sockets) · [Network Troubleshooting](https://www.prepforge.duckdns.org/learn/cn/cn.troubleshooting)

</details>

<details>
<summary><b>Databases</b> · 16 lessons</summary>
<br>

[Relational Model Basics](https://www.prepforge.duckdns.org/learn/dbms/dbms.relational-basics) · [Keys and Constraints](https://www.prepforge.duckdns.org/learn/dbms/dbms.keys-constraints) · [ER Modelling and Schema Design](https://www.prepforge.duckdns.org/learn/dbms/dbms.er-modelling) · [Relational Algebra](https://www.prepforge.duckdns.org/learn/dbms/dbms.relational-algebra) · [Functional Dependencies and Keys](https://www.prepforge.duckdns.org/learn/dbms/dbms.functional-dependencies) · [Normalisation](https://www.prepforge.duckdns.org/learn/dbms/dbms.normalisation) · [Transactions and ACID](https://www.prepforge.duckdns.org/learn/dbms/dbms.transactions-acid) · [Isolation Levels and Concurrency Control](https://www.prepforge.duckdns.org/learn/dbms/dbms.isolation-concurrency) · [Schedules and Serialisability](https://www.prepforge.duckdns.org/learn/dbms/dbms.serialisability) · [Deadlocks in Databases](https://www.prepforge.duckdns.org/learn/dbms/dbms.deadlocks) · [Indexing and B+ Trees](https://www.prepforge.duckdns.org/learn/dbms/dbms.indexing) · [SQL vs NoSQL](https://www.prepforge.duckdns.org/learn/dbms/dbms.sql-vs-nosql) · [Replication and Sharding](https://www.prepforge.duckdns.org/learn/dbms/dbms.replication-sharding) · [Storage and Recovery](https://www.prepforge.duckdns.org/learn/dbms/dbms.storage-recovery) · [Query Processing](https://www.prepforge.duckdns.org/learn/dbms/dbms.query-processing) · [Distributed Transactions](https://www.prepforge.duckdns.org/learn/dbms/dbms.distributed-transactions)

</details>

<details>
<summary><b>Object-oriented C++</b> · 15 lessons</summary>
<br>

[Classes and Objects](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.classes-objects) · [Constructors and Destructors](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.constructors-destructors) · [Access Control and Encapsulation](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.access-encapsulation) · [Inheritance](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.inheritance) · [Polymorphism and Virtual Functions](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.polymorphism-virtual) · [Function and Operator Overloading](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.overloading) · [Static Members](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.static-members) · [Copy Semantics](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.copy-semantics) · [Memory, RAII and Smart Pointers](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.memory-raii) · [Move Semantics](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.move-semantics) · [Abstract Classes and Interfaces](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.abstract-interfaces) · [Composition, Aggregation and Association](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.composition-association) · [Exceptions](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.exceptions) · [Templates](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.templates) · [SOLID and Design Patterns in C++](https://www.prepforge.duckdns.org/learn/oop-cpp/cpp.solid-patterns)

</details>

<details>
<summary><b>Object-oriented Java</b> · 15 lessons</summary>
<br>

[Classes, Objects and References](https://www.prepforge.duckdns.org/learn/oop-java/java.classes-objects) · [Constructors and Initialisation Order](https://www.prepforge.duckdns.org/learn/oop-java/java.constructors-init) · [Access Modifiers and Packages](https://www.prepforge.duckdns.org/learn/oop-java/java.access-packages) · [Inheritance](https://www.prepforge.duckdns.org/learn/oop-java/java.inheritance) · [Polymorphism and Dynamic Dispatch](https://www.prepforge.duckdns.org/learn/oop-java/java.polymorphism) · [Overloading Resolution](https://www.prepforge.duckdns.org/learn/oop-java/java.overloading-resolution) · [Abstract Classes and Interfaces](https://www.prepforge.duckdns.org/learn/oop-java/java.abstract-interfaces) · [static and final](https://www.prepforge.duckdns.org/learn/oop-java/java.static-final) · [equals, hashCode and Strings](https://www.prepforge.duckdns.org/learn/oop-java/java.object-equality) · [Exceptions](https://www.prepforge.duckdns.org/learn/oop-java/java.exceptions) · [Generics](https://www.prepforge.duckdns.org/learn/oop-java/java.generics) · [Collections Internals](https://www.prepforge.duckdns.org/learn/oop-java/java.collections-internals) · [Memory and Garbage Collection](https://www.prepforge.duckdns.org/learn/oop-java/java.memory-gc) · [Nested Classes and Lambdas](https://www.prepforge.duckdns.org/learn/oop-java/java.inner-lambdas) · [SOLID and Design Patterns in Java](https://www.prepforge.duckdns.org/learn/oop-java/java.solid-patterns)

</details>

<details>
<summary><b>Operating systems</b> · 15 lessons</summary>
<br>

[Processes and Threads](https://www.prepforge.duckdns.org/learn/os/os.processes-threads) · [Process States and Context Switching](https://www.prepforge.duckdns.org/learn/os/os.process-states) · [CPU Scheduling](https://www.prepforge.duckdns.org/learn/os/os.cpu-scheduling) · [Synchronisation](https://www.prepforge.duckdns.org/learn/os/os.synchronisation) · [Classic Synchronisation Problems](https://www.prepforge.duckdns.org/learn/os/os.classic-problems) · [Deadlocks](https://www.prepforge.duckdns.org/learn/os/os.deadlocks) · [Memory Management](https://www.prepforge.duckdns.org/learn/os/os.memory-management) · [Virtual Memory](https://www.prepforge.duckdns.org/learn/os/os.virtual-memory) · [Page Replacement](https://www.prepforge.duckdns.org/learn/os/os.page-replacement) · [System Calls and Kernel Mode](https://www.prepforge.duckdns.org/learn/os/os.system-calls) · [Inter-Process Communication](https://www.prepforge.duckdns.org/learn/os/os.ipc) · [File Systems](https://www.prepforge.duckdns.org/learn/os/os.file-systems) · [I/O and Disk Scheduling](https://www.prepforge.duckdns.org/learn/os/os.io-management) · [Concurrency and Multithreading](https://www.prepforge.duckdns.org/learn/os/os.concurrency-multithreading) · [Linux Process and Memory Essentials](https://www.prepforge.duckdns.org/learn/os/os.linux-essentials)

</details>

<details>
<summary><b>SQL</b> · 14 lessons</summary>
<br>

[SELECT Fundamentals](https://www.prepforge.duckdns.org/learn/sql/sql.select-basics) · [NULL Handling](https://www.prepforge.duckdns.org/learn/sql/sql.null-handling) · [Aggregation, GROUP BY and HAVING](https://www.prepforge.duckdns.org/learn/sql/sql.aggregation) · [Joins](https://www.prepforge.duckdns.org/learn/sql/sql.joins) · [Self Joins](https://www.prepforge.duckdns.org/learn/sql/sql.self-joins) · [Subqueries](https://www.prepforge.duckdns.org/learn/sql/sql.subqueries) · [Set Operations](https://www.prepforge.duckdns.org/learn/sql/sql.set-operations) · [CASE and Conditional Aggregation](https://www.prepforge.duckdns.org/learn/sql/sql.case-conditional-agg) · [Common Table Expressions](https://www.prepforge.duckdns.org/learn/sql/sql.cte) · [Window Functions](https://www.prepforge.duckdns.org/learn/sql/sql.window-functions) · [Date and String Functions](https://www.prepforge.duckdns.org/learn/sql/sql.date-string-functions) · [Interview SQL Patterns](https://www.prepforge.duckdns.org/learn/sql/sql.patterns) · [DML, DDL and Constraints](https://www.prepforge.duckdns.org/learn/sql/sql.dml-ddl) · [EXPLAIN and Query Optimisation](https://www.prepforge.duckdns.org/learn/sql/sql.explain-optimisation)

</details>

<details>
<summary><b>DevOps and cloud</b> · 11 lessons</summary>
<br>

[Linux Fundamentals](https://www.prepforge.duckdns.org/learn/devops/devops.linux) · [Linux Networking Commands](https://www.prepforge.duckdns.org/learn/devops/devops.linux-networking) · [Git](https://www.prepforge.duckdns.org/learn/devops/devops.git) · [Docker](https://www.prepforge.duckdns.org/learn/devops/devops.docker) · [Kubernetes Core](https://www.prepforge.duckdns.org/learn/devops/devops.k8s-core) · [CI/CD and GitHub Actions](https://www.prepforge.duckdns.org/learn/devops/devops.cicd) · [AWS Fundamentals](https://www.prepforge.duckdns.org/learn/devops/devops.aws) · [Logs, Metrics and Monitoring](https://www.prepforge.duckdns.org/learn/devops/devops.observability) · [Cloud Security Basics](https://www.prepforge.duckdns.org/learn/devops/devops.cloud-security) · [Kubernetes Advanced](https://www.prepforge.duckdns.org/learn/devops/devops.k8s-advanced) · [Infrastructure as Code and Terraform](https://www.prepforge.duckdns.org/learn/devops/devops.iac-terraform)

</details>

<details>
<summary><b>Core computer science</b> · 5 lessons</summary>
<br>

[How Programs Run](https://www.prepforge.duckdns.org/learn/core-cs/core.program-execution) · [Data Representation](https://www.prepforge.duckdns.org/learn/core-cs/core.data-representation) · [Security Fundamentals](https://www.prepforge.duckdns.org/learn/core-cs/core.security-fundamentals) · [Concurrency Concepts](https://www.prepforge.duckdns.org/learn/core-cs/core.concurrency-qa) · [Rapid-Fire: Top 50 Interview Questions](https://www.prepforge.duckdns.org/learn/core-cs/core.oop-dbms-os-cn-rapid)

</details>

**Seven tools to play with:** [CPU scheduling](https://www.prepforge.duckdns.org/tools/cpu-scheduling) · [Page replacement](https://www.prepforge.duckdns.org/tools/page-replacement) · [Subnet calculator](https://www.prepforge.duckdns.org/tools/subnet) · [Normalisation toolkit](https://www.prepforge.duckdns.org/tools/fd) · [Schedule analyser](https://www.prepforge.duckdns.org/tools/schedule) · [Isolation anomalies](https://www.prepforge.duckdns.org/tools/isolation) · [B+ tree](https://www.prepforge.duckdns.org/tools/bplus)

<sub>Counts from the live product, 28 December 2026.</sub>

## Plans and prices

**Learning is free. Proof is paid.** Anything that teaches is free. Anything that measures, or costs us money to run, is paid.

<p align="center"><img src="docs/media/deck/plans.webp" alt="Learning is free. Proof is paid. Free is $0, Pro is $39 a year or from $12 where incomes are lower, and Campus is $6 per student a year for 100 students or more." width="100%"></p>

| | Free | Pro | Campus |
|---|:---:|:---:|:---:|
| **Price for a year** | **$0** | **$39**, from **$12** where incomes are lower | **$6** per student, 100 students or more |
| All 180 lessons, problems and quizzes | ✅ | ✅ | ✅ |
| Daily study plan | Basic | Full | Full |
| Timed assessments | One a month | Unlimited | Unlimited |
| Readiness | Summary | All nine skill areas | All nine skill areas |
| Sync across devices | – | ✅ | ✅ |
| Run C++ and Java code | – | ✅ | ✅ |
| Class dashboard for the college | – | – | ✅ |

> [!NOTE]
> **These prices are planned, and payments are not built yet.** Everything in the app today is free. Early learners will get notice before any limit starts.

### A year would cost a quarter of LeetCode Premium

<p align="center"><img src="docs/media/deck/prices.webp" alt="Price for one year: AlgoExpert all products $343, NeetCode Pro $199, LeetCode Premium $159, PrepForge Pro $39, planned." width="100%"></p>

| For one year | List price |
|---|---:|
| [AlgoExpert](https://www.algoexpert.io/purchase), all products | $343 |
| [NeetCode Pro](https://neetcode.io/pro) | $199 |
| [LeetCode Premium](https://leetcode.com/subscribe/) | $159 |
| **PrepForge Pro** (planned) | **$39** |

**Where they lead:** running your code, community and reputation. NeetCode and AlgoExpert also teach with video.<br>
**What PrepForge adds:** a daily plan built from your own results, ten subjects instead of only coding, a score that shows its evidence, and $12 a year where incomes are lower.

<sub>List prices checked in December 2026 (LeetCode: October). Sale prices seen: NeetCode $95.20, AlgoExpert $59.</sub>

## Built for every country

Data structures, SQL and system design are asked in software interviews all over the world, so one set of lessons can serve learners everywhere. It is free to learn in any country, and it works on a laptop or a phone.

<p align="center"><img src="docs/media/deck/market.webp" alt="A world map. 850,000 graduates a year in three places to start: the United States 108,503, the European Union 223,623 and India about 520,000. First pilots in Vietnam and India." width="100%"></p>

- **Prices follow local income.** Pro is $39 a year, from $12 where incomes are lower.
- **A new country is quick to add.** It reuses the same lessons and tests. What changes is the price, the language and the colleges we work with.
- **We plan to sell online everywhere.** Paddle would handle payments and sales tax, so a new country needs no local company at the start.

<details>
<summary><b>The numbers behind the map</b></summary>
<br>

| Where we start | Graduates a year | Source |
|---|---:|---|
| United States | 108,503 | [NCES, 2021–22](https://nces.ed.gov/programs/digest/d23/tables/dt23_318.20.asp) |
| European Union | 223,623 | [Eurostat, 2024](https://ec.europa.eu/eurostat/databrowser/view/educ_uoe_grad02/default/table) |
| India | about 520,000 | Our estimate from AISHE 2023–24 |

- **$38 million a year** if they all subscribed for the two years they prepare. That is a ceiling for these three places, not a forecast.
- **48.4 million developers** work worldwide, and face these interviews again when they change jobs ([SlashData, 2025](https://www.slashdata.co/research/developer-population)).
- **$2.8 billion to $5.03 billion** is the forecast growth of interview preparation tools for all professions, 2025 to 2030 ([Business Research Company, 2026](https://www.thebusinessresearchcompany.com/report/interview-preparation-tool-market-report)).

</details>

## Business model

Two customers pay. **Learners** buy Pro when they start applying and need to know whether they are ready. **Colleges** buy Campus to see who is ready, and who needs help, before recruiters arrive. A learner who succeeds gets a job and stops paying. A college has a new final-year class every year.

We will never sell learners' data, run adverts or take money for promising a job. No one can pay to change a score.

<details>
<summary><b>What we would earn from each sale</b></summary>
<br>

| For one year | Pro at $39 | Pro at $12 | Campus, 100 students |
|---|---:|---:|---:|
| Price, before sales tax | $39.00 | $12.00 | $600.00 |
| Payment fee: 5% + $0.50 ([Paddle](https://www.paddle.com/pricing)) | −$2.45 | −$1.10 | −$30.50 |
| Running code: 300 runs per learner ([Judge0](https://judge0.com/)) | −$0.32 | −$0.32 | −$32.03 |
| Support (our estimate) | −$0.50 | −$0.50 | −$100.00 |
| **Left for us** | **$35.73** | **$10.08** | **$437.47** |
| Share of the price | 92% | 84% | 73% |

- These are direct costs. They leave out salaries and marketing.
- Software bills are about **$74 a month** at list prices. About 40 Pro sales a year, split evenly between the two prices, would cover them.
- As an example, **10,000 Pro learners**, half at $39 and half at $12, would bring in **$255,000 a year**, before tax and payment fees.
- Adding a learner costs almost nothing, because SQL runs on their own device and there is no AI bill.

</details>

<details>
<summary><b>How customers find us</b></summary>
<br>

Paid adverts don't work at these prices, so growth has to come from channels that cost time, not money.

1. **Colleges come first.** If 0.7% of free learners buy Pro at $12, 100 of them would leave us about $7. The same 100 students in a paying college would leave us $437.
2. **Search.** Each of the 180 lessons and 279 walkthroughs can answer a question students already type into Google.
3. **Student leads.** One student in each college runs a weekly timed test for classmates, and gets Pro free.
4. **Shareable results.** A learner can post their readiness report, with the evidence behind it, when they apply for jobs.

**The hardest number in the plan:** 1,000 paying learners takes about 48,000 free learners if 2.1% pay, or 143,000 at the lowest regional rate, 0.7% ([RevenueCat, 2026](https://www.revenuecat.com/state-of-subscription-apps)).

</details>

<details>
<summary><b>Why it is hard to copy</b></summary>
<br>

- **An honest score.** Hints lower it, reading does not raise it, and it stays blank without enough evidence.
- **The whole interview in one plan.** Rivals sell coding problems, or videos, or courses. Joining them takes a complete, connected syllabus.
- **Evidence that builds up.** With learners' consent, real results will show which questions best predict passing a timed test.
- **College relationships.** Once a placement office uses the dashboard for one class, the next class starts there too.

The first two exist in the product today. The other two must be earned.

</details>

<details>
<summary><b>What must be true, and how we will test it</b></summary>
<br>

| We assume that | We will test it by | If it is wrong |
|---|---|---|
| Learners come back to the daily plan | 40 of 100 still active after four weeks | Fix the plan before adding anything new |
| Learners pay for proof, not lessons | At least 5 of 100 buy Pro | Test a one-time price for a single job season |
| Colleges pay $6 per student | One of two pilot colleges agrees to pay | Sell to training institutes, or charge per class |
| Search brings learners for almost no cost | 5,000 visitors a month from search by June 2027 | Move effort to student leads and colleges |
| Regional pricing is respected | Fewer than 5% of $12 accounts are mostly used in higher-price countries | Tighten checks on the payment country |

</details>

## Roadmap

<p align="center"><img src="docs/media/deck/roadmap.webp" alt="An open door above three steps: January to March 2027, April to September 2027, and to 2028." width="440"></p>

| When | What we build | Goal |
|---|---|---|
| **Now** | 180 lessons, daily plan, SQL lab, timed tests, revision and readiness | Live, and free |
| **January to March 2027** | Payments, and running C++ and Java. Pilot with 100 students at two colleges in two countries | 40 still active after four weeks, 5 who pay |
| **April to September 2027** | First translated version (Vietnamese) and college dashboards | 1,000 paying learners |
| **To 2028** | More job tracks and languages | Five countries |

## What is not proven yet

- **Nobody has paid yet.** The first pilot is there to find out who will.
- **We run SQL, but not C++ or Java yet.** You solve those on LeetCode and report the result. Self-reported results are kept out of auto-scored totals.
- **Accounts, sync, payments and the college dashboard are not built.** Progress stays in one browser, and clearing site data deletes it. Use **Settings → Export backup**.
- **Scores describe your preparation.** They don't predict whether you will be hired.

<details>
<summary><b>More details worth knowing</b></summary>
<br>

- SQL uses SQLite, with a 3-second limit. Differences from MySQL and PostgreSQL are noted in the lessons.
- 138 of the 417 coding problems have guidance on the method instead of a full walkthrough. The app labels them.
- The coach uses written hints, not AI, so it can't invent an answer.
- Company pages show their sources and dates. Several are marked "not yet verified".

</details>

## Run it yourself

You need Node.js and npm.

```bash
git clone https://github.com/SanTiwari07/PrepForge.git
cd PrepForge
npm install
npm run dev        # http://localhost:5173
```

<details>
<summary><b>All commands</b></summary>

| Command | What it does |
|---|---|
| `npm run build` | Type-check and build the static site into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Unit, content and SQL-execution tests (Vitest) |
| `npm run typecheck` / `npm run lint` | TypeScript and ESLint |
| `npm run test:e2e` | Build, then run the browser, screen-size and accessibility tests in your installed Chrome |
| `npm run verify:code` | Compile every C++/Java snippet and run the code-output questions. Needs `g++` and `javac`; on Windows, samples needing threads or POSIX headers use `g++` inside WSL |
| `npm run check:links` | Check every external link |
| `npm run build:index` | Rebuild the content index after editing content. Also runs before `npm run build`; a test fails if it is stale |
| `npm run build:problems` | Rebuild the problem bank from `research/dsa-problems.verified.json` |

</details>

<details>
<summary><b>How it is built</b></summary>

| Part | Choice |
|---|---|
| App | React 18, TypeScript, Vite, React Router |
| Progress | Zustand, saved in the browser under `prepforge:v1` |
| SQL | SQLite compiled to WebAssembly (sql.js), in a Web Worker |
| Engines | Plain TypeScript in `src/engine/`: daily plan, mastery, readiness, revision |
| Content | Typed files in `src/content/`, loaded one subject at a time |
| Tests | 586 unit tests (Vitest) and 33 browser tests (Playwright, axe) |
| Hosting | Vercel, on every push to `main`. Backup address: [prep-forge-omega.vercel.app](https://prep-forge-omega.vercel.app). `dist/` also works on any static host; fallbacks are included for Netlify and Vercel |

The roadmap and decision log are in [`docs/what_to_do.md`](docs/what_to_do.md). The visual system is in [`docs/DESIGN.md`](docs/DESIGN.md).

</details>

## Credits

**Problem lists:** NeetCode 150 and Blind 75 from NeetCode's public site data, LeetCode study plans (Top Interview 150, LeetCode 75, SQL 50) and the Striver A2Z sheet. Every problem was verified against LeetCode's API. Problem statements are not copied; each links to its official page. See [`research/README.md`](research/README.md).

**Open-source libraries:** React, React Router, Zustand, sql.js (SQLite), highlight.js, marked, Lucide icons, Vite, Vitest, Playwright and axe-core.

PrepForge is independent and is not affiliated with the companies or sites it mentions.

## Licence

© 2026 Sanskar Tiwari. All rights reserved. You may view this project, but you need my written permission to use any part of it. See [LICENSE](LICENSE).
