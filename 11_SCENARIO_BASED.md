# 11. SCENARIO-BASED QUESTIONS (Tech Lead / Senior)

## 11.01. "The site is slow in Production, but we don't know why." How do you start?
**Concept Summary:** A structured approach to performance triage.

**Detailed Answer:**
I start with the "Outside-In" approach. 
1. **Infrastructure:** Check CPU/RAM/Disk of the AWS EC2/K8s nodes. If CPU is at 100%, look for a infinite loop or heavy GC.
2. **Database:** Check for "Long Running Queries" or "Connection Pool Exhaustion".
3. **Application:** Use **distributed tracing (Sleuth/Zipkin)** to find the slowest service. 
4. **Logs:** Search Kibana for sudden spikes in Error 500 or Timeout exceptions.

**Real-Time Project Example / Production Challenges:**
We had a 10-second delay for all "Order" searches. Tracing showed the database was fast (100ms), but the Java service was slow. We took a **Thread Dump** and found that the app was hitting a "Deadlock" on a custom logger. We disabled the slow logger and fixed the latency immediately.

---

## 11.02. "A critical DB update failed in Service B, but Service A already finished."
**Concept Summary:** Handling partial failures in a distributed system (Eventual Consistency).

**Detailed Answer:**
This is why I advocate for the **SAGA Pattern** (explained in 04.05). 
1. **Solution:** Service B must emit a FAILURE event to Kafka. 
2. **Action:** Service A must listen for this event and run a **Compensating Transaction** to "Undo" its work (e.g., mark the order as "Failed" and refund the user). 

---

## 11.03. "We need to migrate 10 million rows from Table A to Table B with zero downtime."
**Concept Summary:** Data migration strategy for production databases.

**Detailed Answer:**
1. **Step 1:** Modify the code to **Write to Both** Table A (Old) and Table B (New).
2. **Step 2:** Run a background script to **Migrate Historical Data** from A to B in small batches (e.g., 5000 rows at a time).
3. **Step 3:** Perform a **Checksum** to ensure all records match.
4. **Step 4:** Deploy new code that only **Reads/Writes to Table B**.
5. **Step 5:** Delete Table A.

**Production Challenges:**
The historical migration script can crash the DB CPU. I always run it during "Off-Peak" hours and add a sleep(500ms) between batches to allow the DB to breathe.

---

## 11.04. "You joined a project with zero documentation and messy code. What is your first step?"
**Concept Summary:** Legacy code management and onboarding.

**Detailed Answer:**
I don't start refactoring Day 1. 
1. **Step 1:** Map the **Domain**. I talk to the Product Owner to understand the "What" before the "How".
2. **Step 2:** Use a tool like **Swagger** or **Spring Modulith** to visualize the dependencies and API contracts.
3. **Step 3:** Start adding **Unit Tests** for the core logic. You cannot refactor safely without a safety net of tests.
4. **Step 4:** Create a README.md and document the "Gotchas" I find during my first week.

---

## 11.05. "A developer is constantly pushing code that breaks the build."
**Concept Summary:** Team leadership and process improvement.

**Detailed Answer:**
It's a process failure, not just a person failure. 
1. **Automate:** I would implement a **Pre-push Git Hook** (Husky) that runs mvn clean install on their local machine. Git literally won't let them push if the build is broken.
2. **Policy:** Implement "Branch Protection" on GitHub. main branch should only accept merges through a Pull Request that has passed all CI checks.

---

## 11.06. "The DB password was accidentally pushed to a public GitHub repo."
**Concept Summary:** Critical security incident response.

**Detailed Answer:**
1. **Immediately Rotate:** Change the DB password in RDS/Postgres immediately. The old password is now "compromised".
2. **Revoke Keys:** Rotate all other secrets (AWS Keys, etc.) found in that commit.
3. **Purge:** Use git filter-branch or the BFG Repo-Cleaner to delete the sensitive commit from the Git history entirely.
4. **Tooling:** Implement **Git Secrets** or **Talisman** in our CI pipeline to "Scan" for passwords before they are committed in the future.

---

## 11.07. "A feature was supposed to take 2 weeks, but it's been 4 weeks. What now?"
**Concept Summary:** Project management and communication.

**Detailed Answer:**
I use "The Rule of Transparent Escalation". 
1. **Communicate:** Notify the stakeholders as soon as I realize it's late. "Late news is bad news; early news is a plan."
2. **Analyze:** Why is it late? Was the scope too large? Were there "Unknown unknowns"?
3. **De-scope:** Can we release a "V1" with 80% of the features now, and the remaining 20% in a separate sprint? 

---

## 11.08. "Your microservice cluster is crashing during a flash sale. What is the emergency fix?"
**Concept Summary:** Crisis scaling and load management.

**Detailed Answer:**
1. **Scale Up:** Immediately increase the number of Pods in Kubernetes.
2. **Load Shedding:** If scaling isn't fast enough, I will **Disable Non-Essential Features**. (e.g., disable the "Recommendations" and "Analytics" services to save CPU for the "Checkout" service).
3. **Rate Limit:** Temporarily tighten the **API Gateway Rate Limiter** to protect the DB from a total crash. It's better to show a "Too many requests" error to 10% of users than to have the whole site down for everyone.

---

## 11.09. "You have a conflict with another Senior Dev about the architecture. How to resolve it?"
**Concept Summary:** Conflict resolution and decision making.

**Detailed Answer:**
I avoid "Opinion wars". 
1. **Whiteboard:** We map out both architectures.
2. **POC (Proof of Concept):** We spend 2 days building a small prototype of both.
3. **Decision Matrix:** We compare them on **Scalability**, **Maintainability**, and **Speed to Market**. 
4. **Final Word:** If we still can't agree, we bring in the Architect or a neutral Lead for a "Tie-breaker" vote. Once the decision is made, we follow "Disagree and Commit".

---

## 11.10. "The 'Payment' service is down, but we don't want to lose the user's order."
**Concept Summary:** Fault tolerance and the "Inbox" pattern.

**Detailed Answer:**
We should use **Asynchronous processing via Kafka**. 
1. **Solution:** The OrderService should save the order to the state PAYMENT_PENDING and drop a message on a Kafka Topic. 
2. **Retry:** When the PaymentService comes back up, it will eventually read the Kafka message and process the payment. The user doesn't see an error; they just get a "Your order is being processed" email 10 minutes later.

---

## 11.11. "Two microservices have a 'Circular Dependency' (A calls B, B calls A)."
**Concept Summary:** Resolving architectural loops that cause startup failures and tight coupling.

**Detailed Answer:**
This is an anti-pattern. 
1. **Redesign:** Move the shared logic into a **Common Third Service (C)**. 
2. **Invert:** Can Service B be modified to be **Event-Driven**? Instead of B calling A, B publishes a Kafka event that A listens for. 
3. **Merge:** If A and B always depend on each other, they might actually belong in the same bounded context and should be merged into a single microservice.

**Real-Time Project Example / Production Challenges:**
Our UserRecord and AuditLog services were calling each other. User needed Audit to log changes, and Audit needed User to get the actor's name. We solved this by using **Kafka**. User now publishes a UserUpdatedEvent, and Audit consumes it and logs the change asynchronously, breaking the circular link.

---

## 11.12. "A Junior Dev wants to use 'EAGER' loading for all Hibernate relationships."
**Concept Summary:** Explaining performance implications and best practices to a team member.

**Detailed Answer:**
I will explain the **N+1 Problem** (03.04) and "Memory Bloat". EAGER loading everything leads to a massive Hibernate query that fetches thousands of unnecessary rows into the JVM heap.
**Advice:** "Default to **LAZY** loading. If you need associated data for a specific screen, use **JOIN FETCH** or an **EntityGraph** only in that one query."

---

## 11.13. "Our Kubernetes Node crashed, and all our services went down."
**Concept Summary:** High Availability and anti-affinity in infrastructure.

**Detailed Answer:**
If all your replicas were on the same node, it's a "Single Point of Failure". 
**Solution:** Implement **Pod Anti-Affinity**. This tells Kubernetes: "Never schedule two replicas of the OrderService on the same physical host". Also, use **Multi-AZ (Availability Zone)** deployments in AWS/Azure so that even if an entire data center goes down, your app stays up.

---

## 11.14. "We have a 100MB JSON payload from a 3rd-party. How to process it in Java?"
**Concept Summary:** Processing large data streams without hitting OutOfMemoryError.

**Detailed Answer:**
Never use ObjectMapper.readValue(json, MyClass.class) for a 100MB file! It tries to load the entire JSON into a single object in RAM.
**Solution:** Use **Jackson Streaming API (JsonParser)**. Iterate through the JSON token-by-token. Process one "Item" object at a time, save it to the DB, and let the GC clean it up before moving to the next item in the stream.

---

## 11.15. "You found a security vulnerability in a library (e.g., Log4Shell)."
**Concept Summary:** Emergency security patching and CVE management.

**Detailed Answer:**
1. **Assess:** Use a tool like **Snyk** or **OWASP Dependency Check** to see which microservices are using that version of the library.
2. **Patch:** Immediately bump the library version in the parent POM and trigger a "Global Rebuild".
3. **WAF:** In the meantime, add a rule to the **Web Application Firewall (WAF)** to block the specific malicious strings (the exploit pattern) at the edge before they hit our Java code.

---

## 11.16. "A microservice is 'Stuck' (Threads are at 100% capacity) but no CPU is being used."
**Concept Summary:** Investigating thread starvation and I/O wait.

**Detailed Answer:**
The app is likely waiting for an external system. I will take a **Thread Dump**. I expect to see all threads in the WAITING state, likely stuck on a DB connection or a REST call to a downstream service that has no timeout.
**Solution:** Implement **Timeouts** (08.19) and a **Circuit Breaker** (04.04).

---

## 11.17. "The database is filling up 100GB of space every day."
**Concept Summary:** Database maintenance and storage management.

**Detailed Answer:**
1. **Analyze:** Which table is growing the fastest? Is it AuditLogs or SessionHistory?
2. **Archiving:** Move records older than 3 months to a "Compressed History" table or export them to **Amazon S3** (cold storage) if they aren't needed for real-time APIs.
3. **Partitioning:** Use **DB Table Partitioning** by Date so we can "Drop" old partitions easily without expensive DELETE queries that lock the table.

---

## 11.18. "A developer says 'Unit Tests are slowing us down. Let's skip them'."
**Concept Summary:** Advocating for quality and technical debt management.

**Detailed Answer:**
I'll show them a "Bug Discovery Curve". Skipping tests makes us fast for 1 week, but within 1 month, we will spend 80% of our time fixing prod regressions instead of building new features. 
**Compromise:** If the tests are slow, let's fix the **Test Performance** (e.g., use mockito instead of @SpringBootTest for logic-only tests) rather than deleting the tests.

---

## 11.19. "The team wants to use MongoDB instead of PostgreSQL for Orders."
**Concept Summary:** Choosing the right database for the domain.

**Detailed Answer:**
"Orders" are highly transactional and require **ACID consistency**. 
1. **Postgres (SQL):** Best for orders because of strict schemas and foreign keys (preventing a payment without an order).
2. **MongoDB (NoSQL):** Best for "Content" or "Product Catalogs" where the schema is loose and you need to scale reads massively. 
**Decision:** Stick to Postgres for the core "Order" ledger, but perhaps use MongoDB for the "User Activity/Audit Feed" where 100% ACID isn't mandatory.

---

## 11.20. "Our API needs to handle 50,000 requests per second."
**Concept Summary:** High-scale architecture design.

**Detailed Answer:**
1. **Vertical Scale:** Use "Large" instances for our Java services.
2. **Horizontal Scale:** Deploy to Kubernetes with "Auto-Scaling" (HPA) enabled.
3. **Caching:** Heavily use **Redis** for all GET requests so we don't hit the DB for every call.
4. **Asynchronous:** Use **Kafka** for all write operations (Eventual Consistency) so the API doesn't wait for DB commits.
5. **CDN:** Cache all static and public read-only content at the **CloudFront/Cloudflare Edge**.

---

## 11.21. "Our API Gateway is the bottleneck. It's slowing down all requests."
**Concept Summary:** Optimizing the entry point of the microservice cluster.

**Detailed Answer:**
1. **Vertical Scale:** Give the Gateway more CPU/RAM.
2. **Horizontal Scale:** Increase the number of Gateway Pods.
3. **Offload:** Move "Heavy" processing (like SSL Termination and JWT Validation) to the **AWS ALB (Application Load Balancer)** or a specialized Auth Proxy. 
4. **Non-Blocking:** Ensure the Gateway is using **Spring Cloud Gateway (Project Reactor)** which is non-blocking. If it's a legacy blocking gateway (like Zuul 1), migrate it immediately.

---

## 11.22. "We have 100+ microservices. How do we manage shared JARs?"
**Concept Summary:** Managing common libraries (DTOs, Utils, Security) across many repos.

**Detailed Answer:**
1. **Nexus/Artifactory:** Use a private Maven repository to host common JARs.
2. **Versioning:** Strictly follow **Semantic Versioning (SemVer)** (e.g., 1.2.3). 
3. **BOM (Bill of Materials):** Create a "Parent POM" or a BOM project that centralizes all common dependency versions so every service is on the same page.
4. **Avoid "Common-Utils":** Don't put everything in one "Common" JAR. It creates a "Monolithic Library" where changing one line forces 100 services to rebuild. Keep libraries small and focused (e.g., security-lib, udit-lib).

---

## 11.23. "A developer wants to use 'Double' for money calculations."
**Concept Summary:** Precision and financial data integrity.

**Detailed Answer:**
I will strictly forbid this. double and loat are for scientific calculations, not money. They suffer from **IEEE-754 rounding errors** (e.g.,  .1 + 0.2 might result in  .30000000000000004).
**Solution:** Always use **BigDecimal** (with a defined Scale/RoundingMode) or a "Long" representing cents (e.g., .00 is stored as 1000).

---

## 11.24. "We have a flaky test that fails 10% of the time. What to do?"
**Concept Summary:** Test reliability and system stability.

**Detailed Answer:**
A flaky test is worse than no test. 
1. **Quarantine:** Immediately move the flaky test to a "Flaky" suite so it doesn't block the main CI/CD pipeline.
2. **Investigate:** Is it a **Race Condition**? A **Static Variable**? Or a **Slow Network/Database**?
3. **Fix:** Use Awaitility for async tests or **Testcontainers** for isolated database tests to ensure a clean, predictable state every time.

---

## 11.25. "Our AWS cost for egress (outbound data) is ,000 a month."
**Concept Summary:** Cost optimization in cloud architecture.

**Detailed Answer:**
1. **Compress:** Enable **GZIP/Brotli** for all REST responses.
2. **JSON Stripping:** Use DTOs to only send the 10 fields the UI needs, not the 100 fields in the DB.
3. **CDN:** Cache expensive read-only data at the edge (CloudFront/Cloudflare).
4. **VPC Endpoints:** Ensure inter-service traffic stays within the same AWS region and uses VPC Endpoints instead of going through the public internet.

---

## 11.26. "The 'Log' partition on our server is full. The app stopped working."
**Concept Summary:** Operational stability and disk management.

**Detailed Answer:**
1. **Emergency:** Delete old .log.gz files immediately to free up space.
2. **Rotation:** Configure **Logback 'SizeAndTimeBasedRollingPolicy'** to compress logs and delete them after 7 days.
3. **Streaming:** Stop storing logs on the local disk! Stream them directly to **Elasticsearch or CloudWatch** and discard the local file immediately.

---

## 11.27. "A microservice is returning 500 errors only for customers in Germany."
**Concept Summary:** Debugging region-specific or localized bugs.

**Detailed Answer:**
This is likely a **Localization/Encoding** issue. 
1. **Triage:** Check the characters in the German name (ä, ö, ü). Is the DB set to **UTF-8**? 
2. **Timezone:** Is the "Germany" timezone causing a negative date calculation? 
3. **Currency:** Is there a missing "Euro" exchange rate in our payment service?

---

## 11.28. "We need to process 1 billion messages from Kafka and save them to Postgres."
**Concept Summary:** High-throughput batch processing.

**Detailed Answer:**
Postgres cannot handle 1 million individual INSERT calls per second.
1. **Batching:** Collect 1000 messages in the Kafka consumer and use jdbcTemplate.batchUpdate() to save them in one statement.
2. **JDBC Optimization:** Use ewriteBatchedStatements=true in the JDBC URL for MySQL/Postgres.
3. **Async:** Use multiple consumer threads (up to the number of Kafka partitions) to parallelize the work.

---

## 11.29. "A developer says 'Swagger documentation is enough for the project'."
**Concept Summary:** advocating for holistic documentation.

**Detailed Answer:**
Swagger is great for API details, but it doesn't explain the "Why". 
**Architecture Document:** We still need an **Architecture Decision Record (ADR)**. Why did we pick Kafka? Why are we using MongoDB? How do the services talk to each other? Swagger won't tell you the "System Context" or the "Data Flow".

---

## 11.30. "What is your process for a Production Release?"
**Concept Summary:** Release management and safety.

**Detailed Answer:**
1. **Staging:** The code must pass all tests in the Staging environment (identical to Prod).
2. **Change Log:** A clear list of what is changing.
3. **Canary:** Deploy to 10% of users first and monitor errors for 30 minutes.
4. **Automated Rollback:** If the error rate for that 10% spikes, the CI/CD pipeline (Jenkins/GitLab) must automatically roll back to the previous stable version in 60 seconds.
