# 🌆 Huawei Cloud Project: ICT Enterprise Migration, Containerization, and Security Platform

**A retail enterprise's ICT test application migrated end to end onto Huawei Cloud: organization level IAM design, a standalone environment running Java, Redis, and MySQL, a full data migration into managed DCS, RDS, and OBS services, containerization on CCE with SWR, and a closing O&M and security pass covering logging, performance testing, application monitoring, and container image scanning.**

This project simulates a retail giant validating Huawei Cloud before migrating its systems. The scenario walks through the same shape a real landing zone project takes: design the organization and network first, prove the application works standalone, migrate its live data into managed cloud services without losing anything, containerize the same application for CCE, then close the loop with observability and security scanning.

---

## 🌐 Why This Project?

A lot of migration demos jump straight to "deploy the app in the cloud" and skip the parts that actually make a migration project succeed or fail: who has access to what, how the network is segmented, whether data actually survives the move, and whether the team can see what is happening once it is live. This project keeps all of that in scope. IAM groups and permissions are designed before a single VPC is created, the Redis, MySQL, and object storage data all get migrated live through DCS, DRS, and OMS with verification steps rather than a leap of faith, and the final containerized version is wired into log analysis, performance testing, application monitoring, and image vulnerability scanning before being called done.

---

## 🗺️ Network Topology

<img width="623" height="369" alt="image" src="https://github.com/user-attachments/assets/bb85888f-0b99-4acf-ba05-0412551a4d7c" />


The whole environment lives in a single `vpc-test`. `ecs-test01` simulates the on premises source system, running MySQL and Redis locally. Data flows out through DCS (Redis), DRS (MySQL to RDS), and OMS (OBS to OBS) into their managed equivalents, all of which feed into the containerized application running on CCE behind an ELB, with IAM, AOM, LTS, APM, and HSS wrapped around the whole environment for access control and observability.

---

## 🧱 Key Huawei Cloud Services Used

- **IAM (Identity and Access Management)**: Organization level user groups, users, and scoped permissions.
- **VPC + VPC Peering**: Network segmentation across dev, test, and production, with controlled connectivity between dev and test.
- **ECS (Elastic Cloud Server)**: Hosts the standalone ICT test application, its local MySQL and Redis instances, and simulates the source environment.
- **OBS (Object Storage Service)**: Object storage for the ICT application's file uploads.
- **DCS (Distributed Cache Service)**: Managed Redis, and the target of a live Redis data migration.
- **RDS (Relational Database Service)**: Managed MySQL, and the target of a live database migration.
- **DRS (Data Replication Service)**: Performs the real time migration of the local MySQL database into RDS.
- **OMS (Object Storage Migration Service)**: Migrates data between two OBS buckets.
- **CCE (Cloud Container Engine)**: Runs the containerized ICT application as a scalable Deployment.
- **SWR (SoftWare Repository for Container)**: Stores the ICT application's container image.
- **ELB (Elastic Load Balance)**: Automatically provisioned by CCE to front the containerized application.
- **AOM (Application Operations Management)**: Central console for log collection, log analysis, and alarm rules.
- **LTS (Log Tank Service)**: Log group and stream storage feeding into AOM, transferable to OBS.
- **CodeArts PerfTest**: API level performance testing for the containerized application.
- **APM (Application Performance Management)**: Java application monitoring for the CCE workload.
- **HSS (Host Security Service)**: Container agent installation and container image vulnerability scanning.
- **SMN (Simple Message Notification)**: Alarm notification topic tied to the log alarm rule.

---

## 🛠️ Tasks

### 🏗️ Task 1: Configuring Organization Permissions and Designing the Network Architecture (50 points)

#### Subtask 1: Design the organization level
Created three user groups on IAM, `dev_group`, `test_group`, and `pro_group`, then created a user named Sam and added Sam to all three groups.

**📷 `1-1-1 user-group`**: (paste screenshot here)

Created three additional users with custom usernames, added them to `test_group`, and granted that group permissions across the full service set the exam required: VPC, ECS, RDS, DCS, DRS, OBS, ELB, CCE, AOM, APM, LTS, SWR, and HSS.

**📷 `1-1-2 permissions`**: (paste screenshot here)

#### Subtask 2: Design the network architecture
Created three non overlapping VPCs, `vpc-dev`, `vpc-test`, and `vpc-od`, each with its own subnet representing a separate department network.

**📷 `1-2-1 vpc-list`**: (paste screenshot here)

Created a VPC peering connection, `peering-dev-test`, between `vpc-dev` and `vpc-test`, with routes configured on both sides so traffic could actually flow once the connection existed.

**📷 `1-2-2 vpc-peer`**: (paste screenshot here)

Created security group `sg-test`, allowing inbound access to port 22 and port 19800 restricted to the egress public IP address of the machine in use, rather than leaving the source open.

**📷 `1-2-3 sg-test`**: (paste screenshot here)

---

### 🚀 Task 2: Deploying a Workload (90 points)

#### Subtask 1: Prepare the environment
Created `ecs-test01` (2 vCPUs, 4 GiB, Rocky Linux 9.0) in `vpc-test` / `sg-test` to simulate the source application server.

**📷 `2-1-1 ecs-test`**: (paste screenshot here)

Created an OBS bucket named in the required `ict-team-name-0001` format, single AZ storage, to hold the application's uploaded files.

**📷 `2-1-2 obs-bucket`**: (paste screenshot here)

#### Subtask 2: Deploy and use the service
Installed JDK 17 and Maven, then edited `/etc/maven/settings.xml` to point at the Huawei Maven mirror so dependency downloads would resolve inside the cloud environment.

**📷 `2-2-1 jdk-mvn`**: (paste screenshot here)

Installed Redis, changed the bind address from `127.0.0.1` to `0.0.0.0` to allow external client connections, set a `requirepass`, then enabled and started the service, confirming connectivity with `redis-cli`.

**📷 `2-2-2 redis`**: (paste screenshot here)

Installed MySQL. One package naming detail worth flagging: the exam guide's suggested package name `mysql*` did not actually resolve, `mysql-server` was the correct package to install. Ran `mysql_secure_installation` to set the root password, remove anonymous users and the test database, and reload privileges, while explicitly keeping remote root login allowed since the application needs it. Logged in and granted `root` remote access from any host, then created the `ict` database.

**📷 `2-2-3 mysql`**: (paste screenshot here)

Cloned the ICT application source, updated `application.properties` with the local database credentials, Redis connection details, and OBS access keys pulled from IAM's My Credentials page, then built the application package with `mvn package`.

**📷 `2-2-4 build`**: (paste screenshot here)

Ran the built jar, registered the `admin` account through the web login page at `EIP:19800`, and used the Redis Operations panel to insert the required key/value pairs.

**📷 `2-2-5 redis-set`**: (paste screenshot here)

Uploaded a test file through the Object Storage Upload panel and confirmed it landed in the OBS bucket.

**📷 `2-2-5 obs-upload`**: (paste screenshot here)

---

### 🔀 Task 3: Migrating and Verifying Service Data (150 points)

#### Subtask 1: Migrate Redis data
Created a DCS Redis instance, `dcs-test` (version 6.0, 4 GB) in `vpc-test`.

**📷 `3-1-1 redis-info`**: (paste screenshot here)

Created an online migration task from DCS's data migration console, migrating from `ecs-test01`'s local Redis into `dcs-test`.

**📷 `3-1-2 redis-mig`**: (paste screenshot here)

With the application still running, inserted new keys through the web interface, then connected to `dcs-test` directly (via DAS) and confirmed the new keys, old keys, and total key count with `get` and `DBSIZE` all matched what was expected.

**📷 `3-1-3 redis-get`**: (paste screenshot here)

#### Subtask 2: Migrate databases
Created an RDS instance, `rds-test` (MySQL 8.0, single node, minimum available specifications) in `vpc-test` / `sg-test`.

**📷 `3-2-1 rds-test`**: (paste screenshot here)

Created a DRS real time migration task to move the local MySQL database from `ecs-test01` into `rds-test`, disabling SSL on both sides for the connection test. One easy step to miss: after configuring everything, the task still has to be explicitly started, it does not begin automatically once created. The check task also needs a 100 percent success rate before proceeding, and any flagged issues link directly to instructions for resolving them.

**📷 `3-2-2 drs-mri`**: (paste screenshot here)

While the task was in incremental migration, registered a new user through the still running application and confirmed that user appeared in the `user` table on the `rds-test` side, proving the incremental replication was live rather than a one time snapshot.

**📷 `3-2-3 user-table`**: (paste screenshot here)

Ran an object level comparison task from the migration's details page and confirmed the results matched.

**📷 `3-2-4 data-check`**: (paste screenshot here)

#### Subtask 3: Migrate OBS data
Created a second OBS bucket in the required `ict-team-name-0002` format, matching the settings of the first.

**📷 `3-3-1 buckets`**: (paste screenshot here)

Used OMS to migrate all data from the first bucket into the second.

**📷 `3-3-2 oms`**: (paste screenshot here)

#### Subtask 4: Verify that the service app can connect to Huawei Cloud services
Updated `application.properties` once more, this time pointing the MySQL, Redis, and OBS connections entirely at the managed `rds-test`, `dcs-test`, and second OBS bucket instead of the local services, then rebuilt the package.

**📷 `3-4-1 config`**: (paste screenshot here)

Stopped the local `mysqld` and `redis` services on `ecs-test01` before relaunching the application, confirming it now depended entirely on the managed cloud services with nothing local left to fall back on.

**📷 `3-4-2 ict-run`**: (paste screenshot here)

Logged in through the browser and confirmed both the Redis operations and OBS upload still worked correctly against the fully migrated backend.

**📷 `3-4-3 cloud-app`**: (paste screenshot here)

---

### 🐳 Task 4: Containerized Deployment and Management (70 points)

#### Subtask 1: Containerize an application
Installed Docker on `ecs-test01`, pulled the `phenompeople/openjdk17` base image, then prepared the artifact directory with the application jar and a run script that launches it and keeps the container alive.

Wrote a Dockerfile based on that image, copying in the jar and run script and setting the container's `CMD` to the run script. Built the image with `docker build -t ict:v1 .`. One build flag was needed to work around a registry compatibility issue: `docker build --provenance=false -t ict:v1 .` (or exporting `DOCKER_BUILDKIT=0` beforehand), since without it the build attaches provenance metadata that Huawei's SWR manifest handling does not accept.

Ran the container locally with port 19801 on the host mapped to port 19800 inside the container, opened that port in `sg-test`, and confirmed the application was reachable at `EIP:19801`.

**📷 `4-1-1 docker-run`**: (paste screenshot here)

Created an organization on SWR, connected the local Docker CLI using the login command generated from the console, then tagged and pushed the `ict:v1` image to that organization.

**📷 `4-1-2 swr-image`**: (paste screenshot here)

#### Subtask 2: Deploy a containerized application
Created a CCE Standard Cluster with two nodes. Worth calling out: the nodes need their own public IP addresses in addition to the cluster's load balancer, since the two serve genuinely different purposes, the ELB handles incoming user traffic while the node's own IP handles outgoing traffic initiated by the system itself, such as pulling images or reaching external services.

**📷 `4-2-1 cce-node`**: (paste screenshot here)

Created a Deployment workload using the `ict:v1` image from SWR, exposed through a LoadBalancer type Service that CCE provisions automatically, and confirmed the application was reachable through that service's access address.

**📷 `4-2-2 cce-access`**: (paste screenshot here)

#### Subtask 3: Manage the application
Manually scaled the workload's pod count up to 4 and confirmed all four pods came up healthy.

**📷 `4-3-1 app-scale`**: (paste screenshot here)

---

### 🔍 Task 5: Application O&M and Security (90 points)

#### Subtask 1: Collect and analyze logs
In AOM, created a log group and log stream, then configured log ingestion from the CCE workload pointed at the application's log path inside the container, generating traffic by visiting the site repeatedly to confirm log collection was working.

**📷 `5-1-1 ict-log`**: (paste screenshot here)

Queried the log stream with a grouped count by host name and rendered the result as a pie chart, confirming traffic was actually balanced across the running pods rather than landing on just one.

**📷 `5-1-2 log-ana`**: (paste screenshot here)

Configured a log transfer task to send the collected logs to the second OBS bucket and confirmed the transferred files appeared there.

**📷 `5-1-3 log-obs`**: (paste screenshot here)

#### Subtask 2: Manage application performance
Created a CodeArts PerfTest project, added a test case targeting the load balancer's public endpoint, configured concurrency mode with 10 concurrent users over a 1 minute test duration, then ran the case in serial mode and reviewed the resulting performance report.

**📷 `5-2-1 perf-test`**: (paste screenshot here)

Enabled APM 2.0 and configured its settings directly on the CCE workload, then generated traffic and reviewed the workload's JVM monitoring metrics from the APM console.

**📷 `5-2-2 apm-mon`**: (paste screenshot here)

#### Subtask 3: Perform application monitoring and security scanning
Created an SMN topic and a matching alarm action rule, then configured a log alarm rule watching for a keyword with escalating severity based on how many matching events appeared within the check window. Generated traffic against the application and confirmed the resulting alarms appeared in the alarm list.

**📷 `5-3-1 log-mon`**: (paste screenshot here)

Installed the HSS container agent on the CCE cluster's nodes, enabled container protection under Asset Management, then located the pushed image on the Container Images page and ran a vulnerability scan against it, reviewing the results once complete.

**📷 `5-3-2 img-check`**: (paste screenshot here)

---

## ✅ Outcome

The ICT test application was validated end to end on Huawei Cloud: an organization level IAM structure and segmented VPC network were designed before any workload existed, a standalone environment proved the application's Redis, MySQL, and object storage dependencies all worked locally, that same data was migrated live into DCS, RDS, and OBS with explicit before and after verification at each step, the application was then fully containerized and deployed to CCE behind an automatically provisioned load balancer, and the finished deployment was wrapped in log collection and analysis, API performance testing, JVM level application monitoring, alerting through SMN, and container image vulnerability scanning through HSS.

---

## 🧠 Skills Demonstrated

Identity and access management (IAM groups, users, scoped permissions) · Networking (VPC design, VPC peering, security groups) · Compute and application deployment (ECS, Java/Maven/Redis/MySQL stack) · Live data migration (DCS Redis migration, DRS real time database migration, OMS object storage migration) · Containerization and orchestration (Docker, SWR, CCE Deployments, LoadBalancer Services, manual pod scaling) · Observability (AOM/LTS log collection and analysis, log transfer to OBS) · Performance testing (CodeArts PerfTest) · Application monitoring (APM JVM metrics) · Security (SMN alerting, HSS container agent and image scanning) · Linux administration (MobaXterm, MySQL, Redis, Docker).

---

> ℹ️ *This project is my own hands on implementation based on the 2024-2025 Huawei ICT Competition (Cloud Track) Global Final scenario. It documents the work I performed; it is not an official solution.*

---

## ✍️ Author

**Made with 💻 by Nidhal Labri**
🔗 [LinkedIn](https://www.linkedin.com/in/nidhal-labri/)
