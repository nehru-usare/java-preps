# 00. INTRODUCTION ROUND

## 00.00. Tell me about yourself
**Concept Summary:** An introductory pitch that focuses heavily on technical ownership and impact, designed to hook the interviewer's interest immediately without sounding rehearsed.

**Detailed Answer:**
Hey, I've been working as a Software Engineer for over 4 years now, primarily focusing on building scalable backend systems using Java, Spring Boot, and microservices architecture. In my current role, I work on a high-throughput transaction processing system where my core focus is not just writing code, but taking end-to-end ownership of features—from design and API contracts to deployment and production monitoring. Previously, my stack heavily focused on monoliths, but over the last 2.5 years, I've heavily transitioned into event-driven microservices using Kafka, where I deal with challenges around distributed transactions and high concurrency. I’m very comfortable diving into legacy code to optimize performance; for instance, I recently refactored an old JPA/Hibernate batch processing module that was causing severe CPU spikes, reducing the processing time by 40%. Beyond coding, I actively participate in code reviews, mentor junior devs when needed, and hold a strong mindset around writing resilient code that survives in production without waking us up at 2 AM. I'm someone who loves solving the *why* and the *how*, not just delivering the *what*. 

**Real-Time Project Example:**
In my current trading platform project, I didn't just implement the matching engine APIs—I also set up the Grafana dashboards for my microservice so that I could monitor Kafka topic consumer lag and JVM heap utilization. Taking that extra step of observability is a standard I hold myself to.

**Production Challenge:**
Early in my career, I deployed code that looked perfect in staging but caused a massive connection pool exhaustion in prod because I didn't gracefully handle third-party API socket timeouts. It taught me the hard way that every external call needs circuit breakers (Resilience4j) and strict timeouts, which is now my default coding philosophy.

---

## 00.01. Explain your current project architecture end-to-end
**Concept Summary:** A structured walk-through starting from the user interface down to the database and infrastructure, highlighting the exact technologies and design patterns used. 

**Detailed Answer:**
In my current project, we've built a microservices-based architecture for an E-commerce/Fintech order management processing system. The frontend (React) communicates with our backend via an API Gateway (developed using Spring Cloud Gateway), which handles rate limiting, basic JWT validation, and routing. Behind the gateway, we have around 12 core microservices built on Java 17 and Spring Boot 3.x. The communication between synchronous services (like User Service fetching profile data) happens via REST and Feign Clients with Resilience4j circuit breakers, but our core execution flow is highly event-driven via Apache Kafka. For example, when an order is placed, the Order Service persists the state in PostgreSQL and immediately drops an `OrderCreatedEvent` onto a Kafka topic. The Inventory Service and Payment Service consume this topic asynchronously. To manage distributed data consistency, we implement the Choreography Saga pattern. If the payment fails, a failure event is published, and the Order Service picks it up to run a compensating transaction (marking the order as CANCELED). We use Hibernate/JPA for ORM, Redis for distributed caching (especially for our product catalog service to reduce DB hits), and everything is containerized via Docker and orchestrated on AWS inside Kubernetes (EKS).

**Internal Working:**
Under the hood, our API Gateway uses an asynchronous Netty server. When a request hits the gateway, it doesn't block a thread per request like Tomcat does; instead, it uses an event loop, allowing it to handle thousands of concurrent connections efficiently before routing to downstreams. Also, our Spring Boot microservices use HikariCP for connection pooling and Micrometer with Prometheus for pulling metrics.

**Best Practices/Optimizations:**
We initially had issues with too many direct REST calls causing cascading failures. Moving the core transaction flow to Kafka decoupled the components. We also implemented idempotency keys on our API endpoints—if a user double-clicks the "Pay" button, the frontend sends the same UUID, and our backend returns the cached response rather than processing the transaction twice.

---

## 00.02. What exactly is your ownership in the project?
**Concept Summary:** Defining the difference between just being a 'coder' versus an 'owner' who handles design, delivery, and maintenance.

**Detailed Answer:**
My ownership goes far beyond just picking up Jira tickets and pushing code. I am the primary owner of two core microservices: the Payment Initiation Service and the Notification Service. For these, I handle the complete lifecycle. During the sprint planning, I review the product requirements and write the technical design docs (LLD - Low Level Design), finalizing the REST API contracts, database schema changes, and Kafka topic payload structures. During implementation, I write the actual Spring Boot code, ensuring high test coverage (around 80% with Mockito and JUnit 5). But my ownership doesn't stop at the PR merge. I am heavily involved in CI/CD pipeline deployments using Jenkins/GitLab CI. If an issue occurs in production, I am usually the first point of contact to investigate the logs via ELK stack (Elasticsearch, Logstash, Kibana) or Datadog. I regularly look at APM (Application Performance Monitoring) to identify slow database queries and add missing indexes. Basically, if my service breaks, I treat it as my personal responsibility to find the root cause, fix it, and write a post-mortem so it never happens again.

**Real-Time Project Example:**
Recently, product management wanted to introduce a new feature: sending an instant WhatsApp notification upon a successful transaction. Instead of waiting for an architect, I proposed the design. I integrated a 3rd-party webhook, implemented a Dead Letter Queue (DLQ) in Kafka for failed messages, and wrote the retry logic. 

**Production Challenges:**
There was an instance where I merged code that passed all tests, but in production, we realized I hadn't added pagination to a JPA `findAll()` call. It worked perfectly in dev with 100 records but caused an OutOfMemoryError in prod with 2 million records. I owned that mistake, hot-fixed it by implementing `Pageable`, and added a SonarQube rule to flag unpaginated queries in the future.

---

## 00.03. Biggest production issue you solved
**Concept Summary:** A focused story on troubleshooting, diagnosing, and fixing a critical production error safely and effectively. 

**Detailed Answer:**
The most challenging production issue I resolved was a massive CPU spike that was bringing our core processing service to its knees every Friday evening. We noticed through our Datadog APM that the CPU utilization of our microservice was hitting 95%+, causing Kubernetes to aggressively kill and restart the pods due to unresponsiveness. The initial thought was that we simply needed more instances, but scaling out didn't solve the core issue. I took point on debugging it. I pulled a thread dump and a heap dump from the production JVM right before it crashed using tools like `jstack` and `jmap`. By analyzing the heap dump in Eclipse MAT, I noticed that millions of `String` objects were being created and immediately garbage collected, putting massive pressure on the Garbage Collector (GC), which caused the high CPU usage. I traced this back to a logging statement! We were logging a massive, complex JSON payload using string concatenation inside a tight loop: `log.debug("Payload is " + massiveObject.toString())`. Even though the log level in production was set to INFO, Java was still eagerly evaluating the string appending before realizing it didn't need to log DEBUG.

**Internal Working:**
Java evaluates method arguments *before* invoking the method. So, `massiveObject.toString()` was creating a huge `String` in heap memory on every single iteration just to pass it to `log.debug()`, which immediately discarded it because the log level was higher.

**Best Practices/Optimizations:**
I fixed it by using parameterized logging: `log.debug("Payload is {}", massiveObject)`. This uses SLF4J's internal mechanism to check the log level *before* resolving the parameters. Furthermore, I moved heavy parsing logic out of the main thread pool boundary. The fix reduced our CPU usage under peak load by 60%, preventing Pod crash loops entirely, and saved the company a significant amount in unnecessary AWS EC2 scaling costs.

---

## 00.04. Why are you switching?
**Concept Summary:** A diplomatic, growth-focused answer that avoids badmouthing the current employer while aligning with the target company's goals.

**Detailed Answer:**
I've learned a tremendous amount at my current company over the last few years, especially when it comes to scaling transactional systems and learning the ins-and-outs of Spring Boot and Kafka in production. However, I feel that I've reached a ceiling in terms of architectural impact. In my current role, the architectural stack is relatively stable and primarily strictly maintained by the principal engineers, meaning the scope for trying new paradigms—like reactive programming, taking ownership of completely greenfield microservices, or tackling harder distributed systems problems—is quite constrained. I am looking to join a team where I can leverage my 4+ years of solid foundation to take on more complex, ambiguous systems-design problems and take 100% ownership of building scalable features from scratch. I'm highly motivated by environments where engineering excellence is paramount, and from what I've researched about your team's current work in modernizing your core platform, it aligns perfectly with the technical challenges I want to solve as a Senior Engineer. I want to build systems that scale, mentor others, and continue to deepen my expertise in cloud-native Java patterns.
