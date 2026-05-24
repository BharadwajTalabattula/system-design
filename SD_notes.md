# Single-server Setup

           server
             |
    --------------------        
   |         |          |          
web app    Database    Cache


# How  user - request flow

1. web browser/ mobile app contact DNS(domain name system) which is linked to IP address, 
Ex:
Real world application:

 https://chatflow-7can.onrender.com/api - this is uRL or DOmine endpoint;
 The domain` chatflow-7can.onrender.com` points internally to one or more real server IP addresses using DNS.
 You can find the current IP using commands like:
 ```js
   nslookup chatflow-7can.onrender.com
 ```

2. Now the DNS send the IP address back to the web browser,
3. with this server IP address the user send a HTTP request to the server;
4. server process the request and send response (JSON/Html page)

Note:
* This setup is ideal for small users; but struggle under heavy traffice;


# Database Types
1. Relational databases 
2. Non-Relational Database (NO-SQL)

# Relational databases
* tables based data storage;
* complex join operations
*  Data consistency
*  integraty

# ACID Properties:
1. Atomicity (All or nothing)
* transaction Demarcation 
     Begin - start
     commit - save only every operation succeed, 
     Rollback - Undoes all, if even one operation fail

2. consistancy 
* the DB from one valid state to another,strictly obeying all predefined rules.

3. Isolation 
* Isolated from other transactions

4. Durability 
* data remainas in case of system failure


# Non-Relational database

* they are 4 types of NOSQL
1. Document Stores
2. Wide-Column Stores 
3. Key-value Stores
4. Graph

# Document Stores
* It is a type of NoSQL database that stores data as documents instead of rows and columns.
Ex:

``` js
// CREATE:
db.students.insertOne({
  'id': 101,
  'Name': 'Bharadwaj',
  'email': 'bharadwaj@gmail.com',
  'city': 'Bangalore'
})

//READ:
db.students.findOne({
  'id' : 101
}) // return the sol based on ID

```
# Wide-Column Stores (Massive distributed hashmap)

1. Data is stored in rows
2. but each row can have different columns
3. Optimized for huge scale and fast reads/writes

Img:
![Alt Text](./images/image.png)

Ex:

```js
Row Key : 101
|---- Column Family: Info
|        |-- name: 'Bharadwaj'
|        |__ city: 'Bangalore'
|_____Column Family: Job
         |__ Company: 'Integramicro'
         |__ Location: 'Jakkur'

// Cassandra CQL- Cassandra query lang

//CREATE:
INSERT INTO university.students (id, name, email)
VALUES (101, 'Bharadwaj', 'bharadwajtalabattula@gmail.com')

101 ___|
       |___ 'name' : 'Bharadwaj'
       |___ 'Email': 'bharadwajtalabattula@gmail.com'

// READ:
SELECT name, email
FROM university.students
WHERE student_id = 101;

result:
name: 'Bharadwaj';
email: 'bharadwajtalabattula@gmail.com'
```

# Graph Databases (Network / Web / Connections)
*  A Graph Database stores data as things and connections between things;

EX:

(student Node) -----[ ENROLLED_IN ] ----(Course Node)

```js
// NODE -1:
student :{
  'Id': 101,
  'name': 'bharadwaj'
}

// Edge

ENROLLED_IN : {
  'Date': 'may, 2026'
}

// Node 2
 Course:{
     'code': 'AI-101',
     'title': 'AI backend engineer'
 }

// Neo4j Cypher 

//Create:
CREATE (s:Student {id: 101, name: 'bharadwaj'})
CREATE (c:Course { code: 'AI-101', title: 'AI backend engineer'})
CREATE (s)-[:ENROLLED_IN {Date: 'May-2026'}]

// Find all courses Bharadwaj is enrolled in
MATCH (s. Student {name: 'Bharadwaj'})-[ENROLLED_IN]-> (c:Course);
RETURN c.title;

```

1. Node - User, Product, Company, City
2. Relationships - FRIEND_OF, WORKS_AT, FOLLOWS, BOUGHT

# Applications
* Netflix/ Amazon
* Users who watched X also watched Y

# Key-value stores 
* Every item is stored as an attribute name('key') along with its value;
* No relationships, 

Ex:

```js
key: id: 101
value: {'name': 'Bharadwaj', 'City': 'Bengalore'}

// Redis Command Syntax

//CREATE:
SET id:101 '{"name": "Bharadwaj, "City": "Bengalore"}'

// READ:
GET id:101
```

# key-value vs doc stores 

*  Key-Value Store db treats value as: just a blob/value
*  It usually does NOT deeply understand fields inside it.
*  Json exist key-value stores; DB doesn't recognise;
*  Doc store DB understands the JSON structure itself.

 Ex:
 ```js

 // Key-Value 
 id:101 = {
  "name": "Bharadwaj",
  "city": "Bangalore"
}

// Doc STore
// Now database can query city = Bangalore
 {
  "id": 101,
  "name": "Bharadwaj",
  "city": "Bangalore"
}
```



# Relational vs Non-Relational DB

1. Relational

* Data is well - structured with clear relationships
* Strong consistency and transactional integrity

2. Non-Relational

* Low latency for rapid responses.
* Data is unstructured or semi- structured.
* Data is not relational;
* scalable storeage for massice data volumns;


# Scaling

* Scaling can be done in two ways

# Vertical Scaling (Scale up)

* Adding more resources to server to handle more traffice; (EX: RAM..)
* It comes with limitations;
* Lack of redundency

# Horizontal Scaling (scale out)

* adding more server, more suitabe for large scale application
* higher fall tollerence



# Implementation
* we implement horizontal scaling using `Load balancer `;
* It is used to distrube load among the servers;

Img: [!Alt text](./images/load_balancer.webp)



# Load balancer
* Load balancers distribute incoming network traffice across multiple servers to ensure no single server bears too much load.

# Load Balancing stratagies

* They are 7 loading balancing stratagies

#  Weighted Round Robin
* Sending incoming requests servers one by one in circular order.

Ex:

Request 1 -> Server1
Request 2 -> Server2
Request 3 -> Server3
Request 4 -> Server1

Note: Problem with basic round robin algorithem is it assumes all servers are equally powerful.

# Weighted Least connections

* Least COnnections load balancing sends new requests to the server with the fewest active connections;

Ex:

Imagine 3servers

Server A -> handling 8 customers
Server B -> handling 2 customers
Server C -> handling 5 customers


* Next req connection will be with B, it also consider time of the connection 


# Least Response Time

* Least Response Time load balancing sends request to the server that is currenlty responding the fastest.

Ex:

Server1 -> response time 40ms
server2 -> response time 120ms
server3 -> response time 60ms

Now new request goes to:
server 1


# IP Hash

* It convert clients IP address  into a numberical hash value using hash function.
* This number is used to connect a user to a specific server.

Ex:
```js
// Req reach to NGINX load balancer, IP hashing execute pipeline:
[Client IP: 192.168.1.45] -> [Hash Function -> 4059]-> [% Pool size (3)] -> [remainder:0] -> [Server A]

// 3 avil serv s-0 s-1 s-2,  target Server index = 4059 (mod 3) = 0
```


# Dynamic Weighted Algorithms

* It give more traffic to stronger servers and less traffic to weaker servers.
* Load balancer contineously moniter the health of the server and adjusts their weights dynamically;
* 

Ex:

```js
// if server hits 80% cpu, its weight drops automatically
S1 -> 64GB RAM + 16 CPU
S2 -> 16GB RAM + 4 CPU
S3 -> old machine

```

# Geographical Algorithms (Geo-routing)

* It usese the nearest server region based on their geographic location.

* It resolves domin names based on where the DNS request originates.


# Consistent Hashing

* unlike standard hasing, consistent hashing ensures that when the number of backend server change; only a tiny fraction of keys are remapped.

* this prevents a massive data loss when scaling up or out


```js
// The problem with standard Hashing

* In SLB, your mapping formula relies on number of servers.

        server index = hash(key) (mod N)
* 4 servers (n=4) one crashes (n=3); this forces existing key to map completely different server
* Invalidating your entire cache and overloading your DB;
```



# Health Checks

* A health check is a real-time monitoring mechanism used to check, if a backend server is alive, healthy, and capable of processing traffic;

```js
//

const express = require('express');
const app = express();
const db = require('./database-client');

app.get('/health', async(req, res)=>{

  try{
    await db.ping(); // check db response
    res.status(200).json({ status: 'UP', database: 'connected'});

  }catch(error){
    res.status(503).json({ status:'DOWN', reason: error.message});

  }
});

app.listen(3000, ()=> console.log('App running on port 3000'))


```

# software Load balancing

1. NGNIX
2. HAPROXY

# Hardware Load balancing

1. f5 load balancers
2. citrix ADC

# Cloud load balancing

1. AWS elastice load balancing
2. Azure load balancing
3. Google cloud load balancing


# Single Point of Failure (SPOF)

* Any component that could cause the whole system to fail if it stops working;

Ex:

Img: [!Alt text](./images/SPOF.jpg)

if loadbalance fail whole system fail in this image;


# Avoid SPOF

# Redundancy

* Keeping backup componenst so system continues working if one fails;
* Redundancy is foundation of High Availability ( HA )

# Health Checks & Monitoring

* Health checks and monitoring continiously detect failures and ensure traffic is sent only to healthy systems, helping eliminates SPOFs and improve reliability.

Ex:
// traffic goes to only s1 and s3
Load Balancer
    |
    |--> Server1 ✅
    |--> Server2 ❌ 
    |--> Server3 ✅



3. Self-healing systems

* System automactically detects problems and fixes itself without human intervention.

Ex:

Failure occurs
      |
Health check detects issue
      |
Bad server removed
      |
New server/container started
      |
Traffic restored


--------------------------------------------------------------------------------------------------------
Date: 10-05-2026

# API (application Programming Interface)
* API  is a set of rules and protocols that allow different software applications to communicate with each other;

1. what is exposed 
2. How others can interact with it
3. What inputs/outputs are expected


Ex:
```js
const express = require('express');
const app = express();

// Middleware to parseJSON data in requests

app.use(express.json());

// /api/greet?name=Alex

app.get('/api/greet', (req, res)=>{
  const name = req.query.name || 'Guest';
  res.status(200).json({message: `Hello, ${name}`});

})

// start server
app.listen(3000, ()=> console.log('Server running on port 3000'));

```

# Design Principles
1. Consistency
2. Simplicity
3. Security
4. Performance


# Consistency
* Consistency means the API should behave in a predictable way everywhere.

Ex:

```js
// consistency
GET /users
GET /users/101
POST /users
DELETE /users/101
```

# Response format

```js
// success:
{
  "status": "success",
  "data": {
    "id": 101,
    "name": "John"
  }
}

// Error:

{
  "status": "error",
  "message": "User not found"
}
```


# Simplicity

* An API should be easy to understad and easy to use.

EX:
```js
// Good API Design
GET /products
// Overcomplicated Design
GET /fetchAllAvailableProductInformationData
```


# Security
* Security protects the API and user data from unauthorized access and attacks.
* Never trust client input directly.

EX:

```js
//secure
GET /accounts
Authorization: Bearer eyJhbGci...

// Not Secure Request
GET /all-bank-data

```

# Performance
* Performance menas the API should respond quickly and efficiently.


# API properties

# Abstraction

* Hiding complex implementation details and exposing only necessary functionality.

Ex:

* without abstraction

```js
const conn = createDBConnection();
const query = "SELECT * FROM users WHERE id=1";
const raw = conn.execute(query);
const parsed = JSON.parse(raw);

// With abstraction
getUserById(1);
```

# Service Boundaries

* It is a conceptual line that isolates a specific business capability, its data, from the rest of software system.

* That ownership area is the service boundary.

Each service owns:
1. its logic
2. its database
3. its APIs
4. its rules


```js
// '/api/inventory/deduct' return json

{
  "itemId": "laptop-123",
  "inStock": true,
  "availableQuantity": 4,
  "warehouseZone": "Aisle-4B"
}

// '/api/orders' return json

{
  "orderId": "ord-99823",
  "status": "processing",
  "totalAmount": 1299.99,
  "estimatedDelivery": "2026-05-22"
}
```


-----------------------------------------------------------------------------------------

# API Styles
* three major API styles

1. REST
2. GraphQL
3. Webhooks
4. gRPC


# REST - Representational State Transfer

* Set rules or Guidlines for how a web browser or app talks to server.
* The main 4 REST actions (CRUD)
* REST is stateless

| Method | Purpose          |
| ------ | ---------------- |
| GET    | Read data        |
| POST   | Create           |
| PUT    | Replace          |
| DELETE | Remove           |

```js
// view all books

//Request:
GET /api/books

// server response:
[
    {"id": 1, "title": "The Hobbit", "author": "J.R.R. Tolkien"},
    {"id": 2, "title": "1984", "author": "George Orwell"}
  ]

```

# GraphQL
* It is a query language for your API;
* REST: either getting too much data you don't need, or having to make multiple separate request to get everythin you do need;
* you specify the exact fields you need, reducing payload size, with less request;
* single engpoint /graphql

Ex:
```js
// REST vs GraphQL


//REST
1. GET/users/1  // return user 1 details
2. GET/users/1/postes //return post of user 1


//GraphQL
{
  user(id: "1"){
    name
    posts{
      title
    }
  }
}

// return exactly the user's name and their post in one single trip;
```
# webhooks
* they are automated messages sent from one server to another(client) when a specific event happens;

```js
// online store, when every a payment is success, you need your server to automatically send them a receipt email;

// Implementing
you register the webhook URL in client whenever the payment is success send details to server;

// wevhook event
// your client POST req url with payload to server;
{
  "event": "payment.succeeded",
  "data": {
    "amount": 2999,
    "currency": "usd",
    "customer_email": "alex@email.com",
    "item": "Classic T-Shirt"
  }
}

// backend server reveices data, and success recient;

```

# gRPC - Google Remote Procedure Call

* It allow a program running on one computer(client) to directly call a method or function on another computer as if that function were local.

* It hides the complexity of networking, feel much like writing standard local code;

# Key concepts
1. The contract : Protocol Buffers(Protobuf)

* Protobuf  as the contract between the client and server, before anycode written, 


2. Fast & small

* Serialize data to binary, making it much smaller and faster than JSON;

3. HTTP/2:

* Uses HTTP/2 for tansport, allowing for features like multiplexing and streaming;


Ex:
```js
// A Greeter Service

// greeter.proto

syntax = "proto3";

// The request: a simple name

message HelloRequest{
  string name = 1;
}

// The response: a greeting message

message HelloReply {
  string message = 1;
}

// The service definition

service Greeter{
  rpc SayHello (HelloRequest) returns (HelloReply);
}

// The Client call(concept)
/*
after compilin the .proto file into code, calling the server looks like a function call;

// Assuming the client stub is already set up...

request = Hello Request(name='world')
response = client.SayHello(request)

console.log(response.message) 
*/

```



------------------------------------------------------------------------------------------

# Network/API Protocols 
* These are the actual wire-level protocols that format, secure, and transmit data packets across the network.

1. HTTP-Based
2. Websockets
3. AMQP



# HTTP (Hyper Test transfer protocol)
* HTTP is language used by your web browser(Like Chrome or Safari) to talk to a website's server;
* HTTP follow REST methods

# Headers
* key-value pairs sent btw client and server to provide essential metadata about the request or response;

# Status code:
| Code | Meaning               |
| ---- | --------------------- |
| 200  | Success               |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |


# Disadvantages
* with plain HTTP anyone on network can read it;


# HTTPs (Hyper Text transfer protocol secure)
* It is the secure version of HTTP.
* It usese secutrity protocol (TLS/SSL) to scramble the data before it leaves your device.


# SSL/TLS Does
* Encryption: It scrambles the data btw browse & website
* Identification: It checks the website is who it claims to be;

# HTTPS Handshake
Before data is sent, the browser and the server perform a quick a TLS Handshake:

* The Hello: Your browser connects to the website and says, "I want to secure our connection. Here are the security versions I support."

The Proof: The website responds with its SSL Certificate (a digital ID card) and its public key.

The Verification: Your browser checks a trusted registry to verify the certificate is real and valid.

The Secret Key: Once trusted, they securely agree on a unique, temporary encryption key used only for that specific session.

From that moment on, all data flowing back and forth is encrypted with that secret key.


Ex:
```js
// HTTP/HTTPs Request:

// when you search for web site (www.netflix.com) and hit enter;


GET /index.html HTTP/1.1  // GET the file named /index.html
Host: www.netflix.com // host specifies the exact website address
User-Agent: Mozilla/5.0  // bowser intro itself 
Accept: text/html // I can read HTML files


// HTTP/HTTPs Response

HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 53

<html>
  <body>
    <h1>Hello, World!</h1>
  </body>
</html>


// HTTP: Hackers can read all the text above perfectly.

// In HTTPS: Hackers only see a useless wall of gibberish (e.g., ax8392jdn!@#sk...)
```



# web Sockets (ws/wss)
* It allows a persistent, two-way connection between a client and a server.

* ws:// -> unencrypted connection like HTTP
* wss:// -> encrypted connection like HTTPs

* Unlike normal HTTP request, where:
   1. client sends request
   2. server sends response 
   3. connection closes

* websockets keep the connectino open continuously.

* Perfect for:
 1. chats
 2. stock market apps
 3. live dashboards



# WebSockets Working
1. starts with http, browser sends an http request:

```js
GET /chat HTTP/1.1
Upgrade: websocket
Connection: Upgrade
```

* This means, convert this HTTP connection into a websocket connection.
* Server replies, 

```js
HTTP/1.1 101 Switching Protocols
```

* after this http ends 
* Websocket connection begins (which allow server to push data independently)
* Same TCP connection stays alive

2. Full Duplex communication

* Now both sides can continuously exchnage messages.
* No repeated req-res cycle


Ex:
```js
// HTTP Chat app
// Every 2 seconds

setInterval(() => {
   fetch("/messages")
}, 2000);
// problems - wasteful, delayed updates, many requests
// This is called polling;



// WebSocket Chat App
// Client connects once:
const ws = new WebSocket("ws://server.com");

// Server instantly pushes messages:
ws.onmessage = (msg) => {
   console.log(msg.data);
};

```

* Efficient and real-time;

# AMQP (Advanced message queuing protocol)
* It is a protocol used to send messages between different applications or services.
* It is a standardized messaging system protocol.

* It is designed for sending messages between services
* asynchrounous communitcation
* queue-based architectures
* reliable delivary
* Event-deriven systems

# Components
1. Producer
  * Application that sends messages.
  Ex: Order Service

2. Exchange
  * Receives messages and decides where to route them

3. Queue
  * Stores messages until consumers process them.

4. Consumer
  * Application that reads messages.

  Ex:
  1. Email Service
  2. Inventory Service


Ex:
```js
// you are build video sharing website; when a user uploads a heavy video file, you need to compress it into multiple resolutions(1080p, 720p), if you do it in mainserver it will freeze; so decouple them using AMQP


//Producer

/* when user hit upload, web app publish a msg to AMQP exchange*/

{
  "event": "video_uploaded",
  "file_path": "/storage/raw/video_99.mp4",
  "user_id": "user_456"
}

// Exchange 

/*AMQP see the message video_uploaded, based on it, it routes this message into a specific queue -> video-compression-queue */


//worker

/*seperate backend server to compres video; when listning to video-compression-queue */


// Worker code listening to the AMQP Queue
channel.consume('video-compression-queue', (message) => {
    const data = JSON.parse(message.content.toString());
    
    // 1. Process the heavy video here
    compressVideo(data.file_path);
    
    // 2. Tell AMQP "I'm done, you can delete it from the queue now"
    channel.ack(message); 
});

```



------------------------------------------------------------------------------------------
Date: 13-05-2026

# Network Stack
1. Application protocols
2. HTTP/HTTPs fundamentals
3. WebSockets 
4. AMQP (Advanced message Queuing Protocol)
5. gRPC (Google Remote Procedure Call)


# Application layer
* It is the sofware layer directly intract with applications(like web browser/email clients);
* Application → Transport → Network → Data Link → Physical

# Responsibilities
* Data Formatting
* User Authentication
* Resource Identification

Ex:

```js
//REST and GraphQL use the HTTP application protocol.
// gRPC uses the HTTP/2 application protocol.

* HTTP/HTTPs
* WebSockets
* MQTT
* AMQP
* gRPC
```

# Transport Layer

* Sits beneath the application layer


* Two primary Protocols:
  1. TCP - Transmission COntrol Protocol
  2. UDP - User Datagram Protocol

# TCP - transmission control protocol

* Connection-oriented(handshake) and highly reliable;
* Guarantees that packets arrive in the exact order they were sent and fixes any lost data.
* order packets

* Used by:
  1. HTTP/HTTPS
  2. gRPC
  3. Database
  4. REST

# UDP - user Datagram protocol

* Connectionless, lightweigth and fast;
* sends data without checking if the receiver is ready or if the data arrived safely;

* Used by:
  1. Video calls
  2. Games
  3. Streaming
  4. DNS


# Network Layer

* Sits beneath Transport Layer
* move data across different netwroks from original source to final destination;

* This layer handles:
  1. Addressing
  2. Routing - find best physical path
  3. Packetization:- move packets across networks

Ex:
192.168.1.10

# Data Link layer
* sits right beneath the network layer;
* This layer handles:
  1. Communcation inside local network
  2. MAC address - a permanent physical address in device's network hardware
  3. Device to device transfer

* Main job is how do nearby devices communicate physically;
 EX:
 1. Laptop talking to WiFi router
 2. PC Connected via Ethernet cable

# Physical Layer

* Actual hardware signals.
* This layer is :
 1. Cables
 2. Antennas
 3. Network cards
 4. Voltages/signals

*  Main job is how are bits physically transmistted?;

# Real Example :

```js
Layer 7: Application (HTTP/gRPC)
Job: Formats the actual API request data.
Visual: Writes the letter: "Give me user 1's profile."

Layer 4: Transport (TCP)
Job: Ensures a reliable connection and targets the specific application.
Visual: Chops the letter into numbered segments and adds Port 443 (Web traffic).

Layer 3: Network (IP)
Job: Finds the path across the global internet.
Visual: Wraps segments into packets stamped with Source IP and Server IP.

Layer 2: Data Link (Ethernet/Wi-Fi)
Job: Moves data locally to the next physical device.
Visual: Wraps packets into frames stamped with your Laptop MAC and Router MAC.

Layer 1: Physical (Cables/Radio)
Job: Converts data into physical signals.
Visual: Transmits the frames as 1s and 0s over Wi-Fi radio waves or copper wire.

```
-----------------------------------------------------------------------------------------
# Restful API(Designing)
*   protocols to follow

# Resource modeling
* In REST, everything is a resource and should be pluralizes in the URL.
* we use HTTP methods to define actions.

Ex:

```js
// /products - resource


{
  "id": "prod_98765",
  "name": "Wireless Noise-Canceling Headphones",
  "category": "electronics",
  "price": 149.99,
  "stock": 42,
  "created_at": "2026-03-15T10:00:00Z"
}
```
> GET/products --> Fetch all products
> GET /products/prod_98765  --> Fetch this specific product
> POST /products -> Create a new product
> PUT /products/prod_98765  -> Update the whole product
> DELETE /products/prod_98765 -> Delete the product

# Filerting, sorting, pagination
* when fetching lists(GET/products ), you never want to dump thousands of items at once.
* use Query Parameters(?) to let the client control the data shape

```js
// production ready  request look like:

GET /products?category=electronic&price_lte=200&sort=-price&page=2&limit=20
```

# Filtering

* Narrow down the results based on specific attributes.

 `category=electronics` (Exact match: only show elextronics)
  `price_lte=200` (Range match:price less than or equal to 200)

# Sorting

* Tell the server how to order the result.
  `sort=-price`(the minus sign - is a common best practice meaning descending order;For ascending, just use `sort=price`)

# Pagination (Offset-based)

* Split the data into small, manageable chunks so the app loads instantly.

   `page=2` (Jump to the second chunk of data)
   `limit=20` (Return exactly 20 items per chunk)

  
  # The API response
  * A great REST API returns both the data requested and metadata about the pagination so the frontend knows how to build it's "Next Page" buttons.

```js
  
{
  "metadata": {
    "current_page": 2,
    "per_page": 20,
    "total_count": 105,
    "total_pages": 6
  },
  "data": [
    {
      "id": "prod_98765",
      "name": "Wireless Noise-Canceling Headphones",
      "category": "electronics",
      "price": 149.99,
      "stock": 42
    },
    {
      "id": "prod_98764",
      "name": "Mechanical Keyboard",
      "category": "electronics",
      "price": 89.99,
      "stock": 15
    }
  ]
}

```

# RESTful best practices

1. Use Proper HTTP status Codes

* ` OK ` for successful fetched/updates
* `201 Created` - successful post request
* `400 Bad Request`-client filtering syntax is broken

2. Graceful Error Handing

* always return a predictable JSON error;

```js
> { "error": "Invalid filter parameter: price_lte must be a number." }
> ```

> **3. Nesting Sub-resources**
> If a resource belongs to another, nest it logically:
> *   `GET /products/prod_98765/reviews` $\rightarrow$ Get all reviews for *only* that headphone product.

```

# GraphQL APL
* GraphQL allows a client to request exactly the data it needs, and nothing more, all from a single endpoint;

* The traditional REST APIs either over-fetch or Under-fetch;
* Over-fecthing: The API sends you a massive chunk of data when you only needed a name
* Under-fecthing: The API doesn't give you enough, forcing you to make 3 sepearte req just to load a page;


# Schema Design and Type System
* Think of the Schema as the offical contract or blue print of your data;
* It defines what data exist and what type it is(strings, numbers, etc..)


```JSON - GRAPHQL

// On our bookstore, we have a book and an Author

// The blueprint of our data

type Book{
   id: ID!
   title: String!
   price: Float
   author: Author!
}

type Author {
    id: ID!
    name: String!
    books: [Book!]!
}

// The ! means the field is required (it can never be empty or null )
```

# Queries & Mutations
* In GraphQL, you don't use GET,POST, or DELETE. 
* Queries: To fetch data(read-only) 
* Mutations: To change data(create, update, delete).

```JSON
// The Query (Fetching Data)
/*
Imagine you want to display a book's title
and its author's name on a mobile screen.
you don't care about price right now.
*/

// Your Request:
query GetBookDetails {
  book(id: "101") {
    title
    author {
      name
    }
  }
}

// The Server's Response:

{
  "data":{
    "book":{
      "title": "The Great Gatsby",
      "author": {
        "name" : "F. Scott Fitzgerald"
      }
    }
  }
}

/*
Notice how the shape of the response matches to the shape of your request perfectly?
No wasted data.
*/

// The Mutation (Changing Data)
/*
 If you want to add a brand new book to the store, you send a mutation.
*/

// Your Request:

mutation AddNewBook {
  createBook(title: "1984", price: 15.99, authorId: "5"){
    id
    title 
  }
}

```
# Error Handing
* In REST, if someting gies wrong, you usually get a status code like 404 NOT found or 500 Server Error.

* GraphQL handles this differently.It always return a 200 OK status code, but it includes an errors array alongside your data.


* This means even if one part of your page fails, the rest of the page can still load.


```JSON
/*
If you look for a book that doesn't exist, the response looks liek this:

{
"error":[
{
"message": "Book with ID 999 not found.",
"loactions": [{ "line":2, "column": 3}],
"path": ["book"]
}
],
"data": {
  "book": null
  }
}
*/

```
# Best Practices
Keep schema small
suer meanigful naming
use input types for mutation
avoid deeply nested queries
implement query depth limits


# Authentication
* Authentication is the security process of verifying the identity of a user, device or system;

# Authentication vs Autherization
* `Authentication` proves who you are
* `Autherization` determines what you are allowed to do once your identity is confirmed.

# Basic auth methods

* there 4 basic auth methods
* The main difference lies in how the credentials are sent and how the server remembers you.

1. basic
2. Digest
3. API keys
4. Session

# Basic
* The simplest form. The client sends the username and password in the request header, encoder in Base64 text.

* Base64 is not encryption, anyone can decode, so use https;

```js
// 1. client request a locked page without credentials

GET/dashboard/HTTP/1.1
Host: example.com

// Server challenges the client, asking for a login

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Secure Area"

// client sends the username/password
GET/dashboard HTTP/1.1
Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=

// server verifices it and grants access

HTTP/1.1 200 OK
Content-Type: text/html


```
# Digest
* An upgrade to Basic Auth. Instead of sending your password over the network in the plain text, the client sends a network hash(MD5) combining the password with a unique, one-time string provided by the server(called a nonce).

```js
// client request a locked page

GET/dashboard HTTP/1.1

// Server says "No, and use this unique 'nonce' to hide password"

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Digest realm="Secure Area", nonce='dcd98b7102dd2f0e8b11d0f600bfb0c0'

// client hashes the password + nonce and send req

GET/dashboard HTTP/1.1
Authorization: Digest username='admin', response="6629fae49393a05397450978507c4ef1",
nonce="dcd98b7102dd2f0e8b11d0f600bfb0c0"

// server does the same, if hashes match, access is granted

HTTP/1.1 200OK

```

# API Keys
* A unique. long, random string generated by the server(like `xyz123_secret_key`)
* It is typically given to developer so their code/scripts can talk to an API without needing a username or password.
* It is usually sent in the headers or as a URL query parameter.

```js
// Client passes the API key directly in the headers

GET/v1/weather?city=London HTTP/1.1
X-API-Key: xyz123_secret_key

// Server looks up the key in the database. If valid, send data.

HTTP/1.1 200 OK
Content-Type: application/json
{ "temperature" : "15C"}

```


# Session-based Auth
* The traditional way web apps handle human users.
* You log in once, the server creates a session file in its database and hands you a card with a `Session ID` written on it via a cookie.

* Your browser automatically attaches this cookie to every future request.

```js
//client logs in with a form

POST /login HTTP/1.1
{"username": "alice", "password": "Password123" }

// Server creates a session in its memory, and sends back the session ID in a cookie

HTTP/1.1 200 OK
Set-Cookie: session_id=abc789xyz; HttpOnly

// Browser automatically includes the cookie on the next request 

GET/profile HTTP/1.1
Cookie: session_id=abc789xyz

// Server checks its memory for session "abc789xyz". Find "alice", return her profile

HTTP/1.1 200 OK
```



# Bearer & JWT Tokens
# Acess & Refresh tokens
# OAuth2
# OpenID Connect
# SSO(SAML, OIDC, OAuth2)
# RBAC
