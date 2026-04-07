# 07. GRAPHQL (Exposure & Usage)

## 07.01. What is GraphQL and how does it differ from REST?
**Concept Summary:** A query language for APIs and a runtime for fulfilling those queries with your existing data. Unlike REST, which has multiple endpoints, GraphQL has a single endpoint (e.g., /graphql).

**Detailed Answer:**
In REST, the server defines the response structure. This leads to:
1. **Over-fetching:** The server returns 50 fields, but the mobile app only needs 2. 
2. **Under-fetching:** The app needs "Order + User + Items", so it has to make 3 REST calls.
In GraphQL, the **Client** defines exactly what it wants in a single query. The server returns exactly that and nothing more.

**Internal Working:**
GraphQL uses a "Schema" (SDL - Schema Definition Language) to define Types and Queries. When a query arrives, the "GraphQL Execution Engine" parses the query, validates it against the schema, and calls "Resolvers" to fetch the data.

**Real-Time Project Example / Best Practices:**
For our Mobile App, we switched to GraphQL. Our "Home Screen" needs a tiny bit of data from 8 different microservices. With REST, the app was making 8 calls over 4G, which was slow. With GraphQL, the app sends 1 query, and our "GraphQL Gateway" aggregates the data internally over the fast 10Gbps cluster network.

---

## 07.02. Explain Schema, Queries, and Mutations.
**Concept Summary:** The core building blocks of a GraphQL API.

**Detailed Answer:**
- **Schema:** The contract between client and server (e.g., 	ype User { id: ID!, name: String! }).
- **Query:** Used to **Fetch** data (query { user(id: "1") { name } }).
- **Mutation:** Used to **Modify** data (mutation { createUser(name: "John") { id } }).

**Internal Working:**
Queries are executed in parallel by the resolver engine for maximum speed. Mutations are executed **sequentially** to prevent race conditions when changing state in a database.

---

## 07.03. What are Resolvers?
**Concept Summary:** Functions responsible for fetching the data for a specific field in the schema.

**Detailed Answer:**
Every field in a GraphQL query has a resolver. If you query user { orders }, GraphQL calls the UserResolver first, then it calls the OrdersResolver for that user.

**Real-Time Project Example / Production Challenges:**
Resolvers can be anywhere! In our project, the UserResolver calls a PostgreSQL database, while the WeatherResolver calls an external 3rd party REST API. GraphQL seamlessly combines data from different sources into a single JSON object.

---

## 07.04. Explain the "N+1 Problem" in GraphQL and the "DataLoader" solution.
**Concept Summary:** The most common performance issue in GraphQL where a query for N items triggers N+1 database calls.

**Detailed Answer:**
If you query users { profile }, the UsersResolver fetches 10 users (SELECT * FROM users). Then, for each user, the ProfileResolver is called 10 times (SELECT * FROM profile WHERE user_id = ?).

**Internal Working:**
**DataLoader** (by Facebook) is a utility that batches and caches these requests. Instead of 10 calls, DataLoader collects all 10 user IDs, waits for the next "Tick" of the event loop, and executes ONE single SELECT * FROM profile WHERE user_id IN (1, 2, ..., 10).

**Real-Time Project Example / Best Practices:**
We strictly use the **java-dataloader** library in our Spring Boot GraphQL app. Before using it, our "Activity Feed" was hitting the DB 50 times per request. After implementing DataLoader, it only hits the DB 2 times, regardless of how many items are in the feed.

---

## 07.05. What is "Introspection" in GraphQL?
**Concept Summary:** The ability of a GraphQL server to share its own schema structure with clients.

**Detailed Answer:**
By querying the __schema meta-field, a client can ask: "What types do you support? What are the fields?". This allows tools like **GraphiQL** or **Apollo Studio** to provide auto-completion and documentation of your API automatically.

**Production Challenges:**
**Security Risk.** You should **Disable Introspection in Production**. Attackers use introspection to map out your entire data model and find sensitive fields they can try to exploit.

---

## 07.06. Explain "Scalar" Types in GraphQL.
**Concept Summary:** The leaf nodes of a GraphQL query—the actual primitive data types.

**Detailed Answer:**
Default scalars are String, Int, Float, Boolean, and ID. 

**Real-Time Project Example:**
Standard GraphQL doesn't have a Date type. We had to implement a **Custom Scalar** for LocalDateTime. We defined how Java's LocalDateTime is serialized into a ISO-8601 string for the JSON response and how it's parsed back into a Java object on input.

---

## 07.07. What are "Fragments" and why use them?
**Concept Summary:** Reusable sets of fields that can be shared across multiple queries.

**Detailed Answer:**
If you have 10 different screens that all need the same UserPreview data (id, name, avatar), you define a Fragment.

`graphql
fragment UserPreview on User {
  id
  name
  avatarUrl
}
# Usage
query {
  currentUser { ...UserPreview }
}
`

**Best Practices:**
I always encourage our UI developers to use Fragments. It ensures that if we add a new "Badge" to the user preview, we only change it in one place in the UI code, and all 10 screens get the update automatically.

---

## 07.08. Explain "Subscriptions" in GraphQL.
**Concept Summary:** Real-time, long-lived connections (WebSockets) used to push data from the server to the client.

**Detailed Answer:**
When a user subscribes to messageAdded(roomId: "1"), the connection stays open. When the server-side logic creates a new message, it "publishes" it to the subscription, and the client receives it instantly.

**Internal Working:**
Subscriptions are usually backed by a message broker like **Redis Pub/Sub** or **Kafka**. This allows the real-time update to reach the user even if they are connected to a different server pod than the one that processed the original mutation.

---

## 07.09. GraphQL Pagination: Limit-Offset vs Cursor-based (Relay).
**Concept Summary:** Managing large lists of data in a GraphQL API.

**Detailed Answer:**
1. **Limit-Offset:** Simple but slow for large datasets.
2. **Cursor-based (Recommended):** The server returns a "Cursor" (an opaque string like YXJyYXljb25uZWN0aW9uOjI=) for each item. The client asks for fter: "cursor".

**Real-Time Project Example / Best Practices:**
We use **Cursor-based pagination (Relay Connection Specification)** for our "Infinite Scroll" feeds. It prevents the "Skipped Item" bug: if a new item is added to the top while a user is on Page 2, a standard offset-based Page 3 would show a duplicate item. Cursors fix this.

---

## 07.10. How to handle Errors in GraphQL?
**Concept Summary:** In GraphQL, you almost always get an HTTP 200 OK, even if an error occurred.

**Detailed Answer:**
The JSON response has an errors array alongside the data object. 

**Production Challenges:**
Never return raw Java stack traces in the errors array. It is a security risk. 
**Solution:** I implement a GraphQLErrorHandler that catches Java exceptions, maps them to professional codes like USER_NOT_FOUND, and logs the actual stack trace only in our internal ELK logs.

---

## 07.11. Client-side Caching: Apollo Client.
**Concept Summary:** How the UI manages GraphQL data locally.

**Detailed Answer:**
Apollo Client maintains a local "Normalized Cache". Every object fetched from the server is stored by its __typename and id. If Screen A and Screen B both need User:1, Apollo only fetches it once and shares the data between screens.

**Real-Time Project Example:**
When a user updates their name via a mutation, we use Apollo's cache.modify to update the local cache instantly. The UI refreshes the "Profile" name immediately without making a new network call.

---

## 07.12. Explain "Directives" (@deprecated, @skip, @include).
**Concept Summary:** Annotations that can be applied to fields or fragments to change the execution behavior.

**Detailed Answer:**
- **@deprecated:** Tells the client a field is old and will be removed.
- **@skip(if: ):** Skips a field if a variable is true.
- **@include(if: ):** Only includes if a variable is true.

**Real-Time Project Example:**
We used @deprecated(reason: "Use fullName instead") on our 
ame field. This allowed us to modernize our API while giving our mobile developers 6 months to migrate their code.

---

## 07.13. GraphQL over HTTP: GET vs POST.
**Concept Summary:** How queries are actually sent over the wire.

**Detailed Answer:**
- **POST (Default):** The query string is in the JSON body. This handles large queries easily.
- **GET:** The query is passed as a URL parameter. This is useful for **CDN Caching**.

**Best Practices / Performance:**
For public, read-only data (like a product catalog), we use GET requests. This allows our Amazon CloudFront CDN to cache the GraphQL response at the edge, reducing the load on our backend servers by 80%.

---

## 07.14. Security: Depth Limiting and Complexity Analysis.
**Concept Summary:** Protecting the server from "Malicious/Recursive" queries.

**Detailed Answer:**
An attacker can send a circular query: user { friends { friends { friends ... } } }. This will cause the server to hit the DB thousands of times and crash.

**Solution:**
1. **Depth Limiting:** Max depth of 5.
2. **Complexity Analysis:** Assign a "Cost" to every field (e.g., User cost 1, Orders cost 10). If the total query cost is > 100, reject it.

---

## 07.15. Why use GraphQL for Microservices? (Schema Stitching vs Federation).
**Concept Summary:** Combining multiple microservice schemas into one "Supergraph".

**Detailed Answer:**
- **Schema Stitching:** A central gateway manually "merges" schemas. Hard to maintain.
- **Apollo Federation (Standard):** Each microservice defines its own part of the schema and can "extend" types from other services. The gateway (Apollo Router) automatically builds the query plan across the cluster.

**Real-Time Project Example:**
Our UserRecord is in the AccountService, but their PurchasedTickets list is in the BookingService. With Federation, the BookingService says: "I am extending the User type by adding a 	ickets field". The UI just queries user { name tickets { id } }, and the Federation Gateway handles the split orchestration.
