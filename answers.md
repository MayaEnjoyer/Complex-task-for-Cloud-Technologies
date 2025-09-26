<h1 align="center">
 <img src="images/intro2.png">
  <br />
Cloud Computing and services
</h1>

#### In this work, we will do the complex task about cloud technologies and services. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

![Cloud Computing](images/Cloud_Computing1.gif)


<h1 align="center">

    Business objectives for the application:

</h1>

>Performed by Hubar Maksym:

### 1) Context and problem: 

#### The online taxi ordering market is fragmented: the user is forced to open Uklon/Uber/Bolt (and local services) separately, compare fares, car classes and delivery time, which increases the decision-making time and the risk of overpayments. In small cities, the situation is complicated by the partial/incomplete presence of national services and the dominance of local carriers. In parallel, operational teams need tools for secure maintenance of user/driver directories and order control. MayTaxi addresses both needs: a “single window” for the client and a separate secure administration loop.

>Performed by Bilous Maya:

### 2) Target audience: 

- Passengers in Kyiv (and other cities) who need to quickly choose a profitable trip with the desired car class and a transparent price.

- Administrators/service support who need to manage a database of users, drivers, and orders with access restrictions.

### 3) Value proposition:

- For the passenger: one application shows the route map, compares approximate fares of different services (by selected car class) and allows you to quickly book a trip. This reduces search time and reduces the likelihood of overpayments.

- For operations: a separate admin client with authorization allows viewing/adding users and drivers and controlling trip records without access to sensitive passenger data (passwords are stored securely).

>Performed by Mykhalyov Vladislav: 

### 4) Business goals: 

1) **Reduction of time to select a service** (up to X seconds from entering addresses).

2) **Savings in the cost of the trip for the user due to transparent comparison of tariffs** (the goal is to reduce the average check by N%).

3) **Operational transparency:** full history of trips and changes to directories in the database, access control by roles (USER/ADMIN).

5) **Data quality:** a single source of truth regarding users/drivers/orders, minimum duplication.

### 5) Key Scenarios (MVP): 

🟣 **Passenger:** registration/login → enter “from/to” → select car class → get a comparison of fares of three services → confirm trip (create record in DB) → view history.

🟣 **Administrator:** secure login (root/ADMIN role) → view user/driver lists → add new records → control orders.

>Performed by Slyusarchuk Anton: 

### 6) Limitation: 

> Tariffs are calculated centrally on the server based on service and car class configurations, so the estimate is approximate and depends on the actual conditions of the trip.

> Security and privacy: authentication via tokens, role separation, password hashing; admin does not see user passwords.

> Modularity: client and admin are separate isolated applications that interact with the server and a shared database.

---

<h1 align="center">

    Technology stack and cloud of choice:

</h1>

>Performed by Hubar Maksym:

### Why AWS?

#### We chose the AWS (Amazon Web Services) cloud because this cloud is a perfect fit for our project, since in our application we use a stack (JavaFX Desktop client + Node.js/Express backend + MySQL in Docker Compose), which is a perfect fit for AWS managed services:

- **Managed DB:** Amazon RDS for MySQL with automatic backups, Multi-AZ, zero-downtime updates and mature monitoring. This removes the risks of “self-administering” MySQL on VMs.

- **Serverless containers:** ECS on Fargate — that is, we don’t need to manage EC2, we just provide a Docker image. They also scale well with short REST APIs on Express.

- **Secrets and keys:** AWS Secrets Manager / Parameter Store for DB_PASSWORD, JWT_SECRET, GOOGLE_MAPS_API_KEY (GMapsFX). This will minimize the leakage of private data.

- **Network and security:** VPC + Security Groups + ALB + AWS WAF/Shield they provide a basic Zero-Trust model and TLS (ACM).

- **Monitoring:** CloudWatch Logs/Metrics/Alarms — container stdout logging, load metrics, alerts.

- **CI/CD without secrets:** GitHub Actions OIDC → ECR/ECS (deploy without saving access keys).

- **Scaling and TCO:** automatic scaling by metrics, the ability to switch to Graviton architecture for savings, and for the educational dev environment — minimal configuration with small limits.

### What tools do we choose?

#### The client (Java 17 + JavaFX 21 + GMapsFX) is a desktop that we fully control: the user enters “from/to”, selects the car class, after which the program builds a route on Google Maps and sends a request to the backend (Node.js/Express) via HTTPS. On the perimeter, the traffic is received by AWS ALB, then it goes to ECS Fargate (a container with a service). The backend performs business logic (calculation/comparison of tariffs, CRUD of trips/drivers/users) and works with RDS for MySQL in private subnets. Authorization — JWT: after login, the client receives a token and then goes with it to protected endpoints. We do not keep secrets (DB_PASSWORD, JWT_SECRET, GOOGLE_MAPS_API_KEY) in the code — we take them from AWS Secrets Manager as container environment variables. Logs are sent to CloudWatch, where alerts are configured.

#### Schematically, the chain looks like this: 
```
JavaFX client → Route53 (domain) → ALB (TLS/ACM) + WAF → ECS Fargate (Express) → RDS MySQL (private network), with secrets from Secrets Manager and monitoring in CloudWatch.
```

>Performed by Slyusarchuk Anton:

### Environments and dev cycle: 

🟣 Locally we develop in Docker Compose: `api + mysql`, fast iterations without unnecessary “admin”.

🟣 Stage/Prod on AWS — the same application, but as a container on ECS Fargate and a managed DB in RDS. The difference in configs: different environment variables, different keys/secrets, different limits.

🟣 Advantage: the dev cycle corresponds to the prod environment (containers here and there), and we do not “maintain” the DB in prod manually — RDS does backups, updates, Multi-AZ.

### CI/CD (deployment): 

1) GitHub Actions builds Docker image, runs tests/scripts, does a simple security check.

2) Pushes image to Amazon ECR (OIDC - no long-lived keys).

3) Updates ECS Service (rolling update): ALB healthcheck ensures that new tasks are green, and only then do old ones leave.

>Performed by Mykhalyov Vladislav:

### Safety that must be established during operation:

> **TLS everywhere:** domain in Route53, certificate in ACM, HTTPS on ALB.

> **WAF/Shield:** managed rule sets against SQLi/XSS/bots.

> **Least privilege IAM:** ECS service role that sees exactly its secret/its ECR repository.

> **Secrets Manager:** no secrets in the repository or in the image, keys are updated by rotation.

> **RDS in a private subnet:** access only from ECS via Security Group; no direct internet exposure.

> **CORS/Rate limit on API (Express-middleware + WAF):** we don't let clients do unnecessary things.

> **CloudTrail/CloudWatch:** audit of account actions and application logs at hand.

### Config and secrets: 

ENV (in prod with Secrets Manager):

- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`

- `JWT_SECRET`, `JWT_TTL`

- `GOOGLE_MAPS_API_KEY` (server proxy, so as not to expose the key in the client)

- `CORS_ORIGIN`, `RATE_LIMIT_RPS`

- `LOG_LEVEL`, `NODE_ENV`, `PORT`

In docker-compose.yml we have .env.local locally (we do not commit), in prod — the same keys are provided as ECS task → secrets/environment with Secrets Manager.

---

>Performed by Bilous Maya:

#### Conclusions: In the complex task number 1, we considered global cloud services and designed how our MayTaxi application would work in the cloud. First, we clearly formulated the business objective: to reduce the time and cost of choosing a ride in the fragmented taxi market by providing a “single window” for the passenger and a secure administration loop. We defined the target audience (passengers and administrators), the value proposition (fare comparison, fast booking, transparency), the business goals (reduction of time to decision, cost savings, operational transparency, data quality), MVP scenarios (passenger/admin) and key constraints (centralized fare calculation, tokens/JWT, password hashing, client and admin modularity). Next, we chose AWS as the cloud platform, justifying the compatibility of our stack (JavaFX + GMapsFX on the client, Node.js/Express on the backend, MySQL in the database) with AWS managed services: RDS for MySQL (backups, Multi-AZ, monitoring), ECS Fargate (containers without instance management), ALB + WAF/Shield (TLS/perimeter protection), Secrets Manager (secret management), CloudWatch (logs/metrics/alarms), and Route 53/ACM (domain/TLS). We described a consistent end-to-end flow: JavaFX client → Route53 → ALB (TLS/ACM) + WAF → ECS Fargate (Express API) → RDS MySQL (private subnets) with secrets from Secrets Manager and monitoring in CloudWatch; defined environments and dev cycle (locally — Docker Compose, in stages — the same container in ECS + managed DB in RDS), as well as CI/CD via GitHub Actions → ECR/ECS with OIDC (deployment without long-lived keys). Separately, we recorded basic security and operational requirements: TLS everywhere (ACM/HTTPS), managed WAF/Shield rules, least-privilege IAM, secret transfer to Secrets Manager, RDS isolation in private subnets, CORS/Rate-limit on API, auditing via CloudTrail/CloudWatch, as well as a standard set of configuration variables (DB_, JWT_, GOOGLE_MAPS_API_KEY, CORS/RATE_LIMIT, LOG_LEVEL/NODE_ENV/PORT).




















































































































