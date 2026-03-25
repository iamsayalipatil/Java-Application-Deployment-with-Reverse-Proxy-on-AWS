# Project: 1 Java Application Deployment with Reverse Proxy on AWS

This project is about running a Java Student Registration website on AWS.

The website runs on Apache Tomcat, which handles all the backend work (like processing user data). In front of it, Nginx is used as a reverse proxy. It receives requests from users and sends them to the application, making the system more secure and faster.

All student data is stored in a MySQL database using Amazon RDS, which safely manages the database on AWS.

## Project Structure

     Client Browser 
        |
    Reverse Proxy (Nginx/Apache) on Public EC2-port 80
        |
    Java Application Servers (Tomcat) Private EC2-port 8080
        |
    RDS (Mysql)


<p><img src="Copilot_20260324_142333.png" alt="Instance"></p>


## AWS Tools and Services Used 
* Amazon EC2 (2 instances)

Used to run two servers – one for the backend application (Apache Tomcat) and one for the proxy server (Nginx).
* Amazon RDS

Used to store student data in a MySQL database without managing the database manually.
* Apache Tomcat

Runs the Java application and handles user requests on port 8080.
* Nginx

Accepts user requests and forwards them to the backend server securely.
* AWS Security Groups

Control which traffic is allowed between servers and from users, helping to secure the system.




### Security groups Setup

| Security Group | Attached To | Rule |
| --- | --- | --- |
| **proxy-sg** | Proxy EC2 | Allow **port 80** from **0.0.0.0/0** (public access) |
| **backend-sg** | Backend EC2 | Allow **port 8080** only from **sg_proxy** |
| **rds-sg** | RDS Instance | Allow **port 3306** only from **sg_backend** |


<p><img src="sg.png" alt="Instance"></p>





## Deployment Setup

### 1. EC2 Instances

Two virtual machines were set up using Amazon EC2 on AWS to support the application.

* backend-server: The backend-server instance is used to run the application on Apache Tomcat. It handles all backend processing and is kept private, meaning it can only be accessed internally on port 8080 for better security.

* proxy-server: The proxy-server instance runs Nginx, which is open to the public on port 80. It receives requests from users and forwards them to the backend server.




<p><img src="ss/Screenshot 2026-03-19 151633.png" alt="Instance"></p>


### Deploying Application on Tomcat

The Java Student Registration application was deployed on the backend Amazon EC2 instance by placing the student.war file in the Tomcat webapps folder. The server was started, and the application ran on port 8080.

The application access internally:

    http://<backend-private-ip>:8080/student

The application is made publicly accessible through the Nginx, which forwards user requests to the backend server at:

    http://54.85.65.138/student


<p><img src="ss/Screenshot 2026-03-19 154833.png" alt="Instance"></p>


### 2. RDS Instance


The studentdb database was created using Amazon RDS and successfully connected to the backend Amazon EC2 instance. This connection enables the application to safely store and retrieve student information from the database.

    Current State: Available | Database Engine: MySQL | Location: us-east-1


<p><img src="ss/Screenshot 2026-03-19 151653.png" alt="Instance"></p>


### MySQL Database Setup on Amazon RDS

An Amazon RDS MySQL database named student-db was created and connected to the backend Amazon EC2 instance.

The database and tables were created from the EC2 server using the MySQL command line, which helped confirm that the connection between the EC2 instance and the database is working properly.

    CREATE DATABASE studentapp;
    USE studentapp;

    CREATE TABLE student (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    name          VARCHAR(100),
    address       VARCHAR(200),
    age           INT,
    qualification VARCHAR(50),
    percentage    INT,
    year_passed   INT
    );


### Nginx Reverse Proxy Setup 

Nginx installed on the proxy Amazon EC2 instance is set up to redirect all /student/ requests to the backend Apache Tomcat server.

The application can be accessed only through the proxy server’s public IP, while the backend server running on port 8080 is not exposed to external users.


    server {
     listen 80;
     location /student/ {
        proxy_pass http://<backend-private-ip>:8080/student/;
        }
    }

### Record Saved Successfully

The student registration information entered through the application form is successfully stored in the Amazon RDS MySQL database.

To confirm that the data was saved correctly, a query was executed using the MySQL command line (SELECT * FROM student;) from the backend Amazon EC2 instance. The result showed that student record were inserted properly into the database, verifying that the data storage process is working as expected.

<p><img src="ss/desc stu.png" alt="Instance"></p>

<p><img src="ss/Screenshot 2026-03-19 154913.png" alt="Instance"></p>


### Application Traffic Flow

     Client Request (User Browser)
               ↓
    The request is sent to the public IP of the proxy server running Nginx on Amazon EC2 (Port 80)
               ↓
    Nginx acts as a reverse proxy and forwards the request to the backend server
               ↓
    Backend Amazon EC2 instance running Apache Tomcat (Port 8080 – Private) processes the request
               ↓
    The application interacts with the database hosted on Amazon RDS MySQL (Port 3306 – Secured and Isolated)



### Challenges Faced During the Project


1. Instance Connectivity Issues

Establishing a secure connection between Amazon EC2 instances and Amazon RDS was challenging due to security group and network configuration errors.

2. Database Connection Errors

Initially, the Java application failed to connect to the MySQL database because of incorrect endpoint, username, or port configuration.

3. Nginx Reverse Proxy Configuration

Setting up Nginx correctly to forward requests to the backend server required proper configuration of proxy rules and paths.

4. Port and Security Restrictions

Ensuring that port 8080 (backend) and port 3306 (database) were not publicly accessible while still allowing internal communication was a key challenge.


### Final Outcome

The project Java Application Deployment with Reverse Proxy on AWS was successfully completed using Amazon Web Services. The application runs on Amazon EC2 with Apache Tomcat, while Nginx is used as a reverse proxy for secure access. The data is stored in Amazon RDS MySQL.

Overall, the system works properly, ensures security, and successfully handles user requests from frontend to database.



###  👤 About the Author

Hi, I'm **Sayali Patil** — a passionate *Cloud & DevOps Learner* ☁️

📧 Email: rajputsayali1104@gmail.com

🔗 LinkedIn: https://linkedin.com/in/sayali-patil-599464362

🐱‍💻 Github: https://github.com/iamsayalipatil

✍️ Medium: https://medium.com/@SayaliPatil1104