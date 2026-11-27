# AWS-Competition-Task-1

# TASK 1: Web Application Deployment with Amazon RDS

## 1. Project Overview

This project demonstrates the deployment of a publicly accessible web application on Amazon EC2 and the integration of a private Amazon RDS MySQL database.

The application server is hosted in a public subnet, while the RDS database is deployed in private subnets across two Availability Zones. The database is not publicly accessible and accepts connections only from the EC2 instance's security group.

## Diagram 

![](diag.png)

## 2. Business Scenario

A company wants to host its web application on AWS. The application must be accessible to users over the internet, but customer information must be stored securely in a private database.

The solution uses Amazon EC2 to host the web application and Amazon RDS MySQL to store customer records.

## 3. Architecture

- **Amazon VPC:** Custom network environment.
- **Public Subnet:** Hosts the EC2 application server.
- **Private Subnets:** Used for the RDS DB subnet group across two Availability Zones.
- **Internet Gateway:** Provides internet connectivity to the public subnet.
- **Amazon EC2:** Ubuntu server hosting the web application.
- **Amazon RDS:** Private MySQL database.
- **Security Groups:** Restrict access to the database and application server.

### Architecture Flow

```text
                    Internet
                       |
                Internet Gateway
                       |
              Public Route Table
                       |
               Public Subnet
               10.0.1.0/24
                       |
                Ubuntu EC2
              Web Application
                       |
           EC2 Security Group
                       |
                 TCP 3306
                       |
              Private RDS MySQL
                 company_db
                /          \
       Private Subnet 1   Private Subnet 2
         10.0.2.0/24        10.0.3.0/24
        Availability Zone  Availability Zone
```

## 4. AWS Infrastructure Configuration

| Resource | Configuration |
|---|---|
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet 1 | 10.0.2.0/24 |
| Private Subnet 2 | 10.0.3.0/24 |
| Internet Gateway | Attached to custom VPC |
| Public Route Table | 0.0.0.0/0 → Internet Gateway |
| EC2 Instance | Ubuntu |
| Web Server | Apache |
| Database | Amazon RDS MySQL |
| DB Name | company_db |
| DB Port | 3306 |
| RDS Public Access | Disabled |

## 5. Implementation Steps

### Step 1: Create Custom VPC

- Create a VPC with CIDR `10.0.0.0/16`.
- Enable DNS resolution and DNS hostnames.

### Step 2: Create Subnets

Create the following three subnets:

- Public subnet: `10.0.1.0/24`
- Private subnet 1: `10.0.2.0/24`
- Private subnet 2: `10.0.3.0/24`

Create the private subnets in two different Availability Zones.

### Step 3: Configure Internet Gateway

- Create an Internet Gateway.
- Attach it to the custom VPC.

### Step 4: Configure Public Route Table

Create a public route table and add the following route:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Associate the public route table with the public subnet.

### Screenshot 1 : VPC Architecure 

![](ss-1.png)

### Step 5: Launch Ubuntu EC2 Instance

- Launch an Ubuntu EC2 instance in the public subnet.
- Enable public IP assignment or assign an appropriate public endpoint.
- Configure the approved access method.
- Configure the EC2 security group for web access and approved administration.

### Screenshot 2 : ubuntu Instance

![](ss-2.png)


### Step 6: Install Apache Web Server

Update the package repository and install Apache.

```bash
sudo apt update
sudo apt install apache2 -y
```

Check the Apache service:

```bash
sudo systemctl status apache2
```

Create a customized HTML page:

```bash
sudo nano /var/www/html/index.html
```

Example HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS Competition</title>
</head>
<body>
    <h1>Welcome to My AWS Web Application</h1>
    <h2>Participant: Sanika Satish Yadav</h2>
    <h3>Competition Identifier: TASK 1</h3>
    <p>Web Application hosted on Amazon EC2.</p>
    <p>Database powered by Amazon RDS MySQL.</p>
</body>
</html>
```

Access the application using the EC2 public IP address.

### Screenshot 3 : Accessing ubuntu 

![](ss-3.png)

### Step 7: Create RDS DB Subnet Group

- Create an RDS DB subnet group.
- Select the custom VPC.
- Add the two private subnets from different Availability Zones.

### Screenshot 4 : Created DB Subnet Group

![](ss-4.png)

### Step 8: Create Amazon RDS MySQL Instance

- Select MySQL as the database engine.
- Configure the database instance.
- Select the custom VPC.
- Select the DB subnet group created earlier.
- Disable public accessibility.
- Attach the RDS security group.

### Step 9: Configure RDS Security Group

Configure the RDS security group with the following inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | EC2 Security Group |

The database must not allow inbound MySQL access from the public internet.

### Step 10: Connect EC2 to RDS

Install the MySQL client on Ubuntu:

```bash
sudo apt update
sudo apt install mysql-client -y
```



### Step 11: Create Database and Table

Create the database:

```sql
CREATE DATABASE company_db;
```

Select the database:

```sql
USE company_db;
```

Create the customers table:

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    city VARCHAR(50)
);
```

### Step 12: Insert Customer Records

```sql
INSERT INTO customers (customer_name, email, city)
VALUES
('Rahul Sharma', 'rahul@example.com', 'Pune'),
('Priya Patil', 'priya@example.com', 'Mumbai');
```

### Step 13: Retrieve Customer Records

```sql
SELECT * FROM customers;
```


### Screenshot 3 : Records Insertion and Retriveing 

![](ss-5.png)

The query should display the inserted customer records.

## 6. Security Configuration

### EC2 Security Group

Configure the required inbound rules for:

- HTTP (TCP 80) – Public access.
- SSH (TCP 22) – Restricted to the approved source IP, if SSH is the approved access method.

### RDS Security Group

- MySQL (TCP 3306) – Source: EC2 security group only.
- No public inbound access to the database.

### Security Best Practices

- Keep RDS public accessibility disabled.
- Restrict database access using security groups.
- Use strong database credentials.
- Do not store database passwords in public repositories.
- Use the approved EC2 access method.

## 7. Testing and Validation

| Test | Expected Result |
|---|---|
| Access EC2 public IP in browser | Customized webpage loads |
| Apache service status | Active |
| Connect from EC2 to RDS | Successful |
| Create company_db | Successful |
| Create customers table | Successful |
| Insert two records | Successful |
| Retrieve records | Customer data displayed |
| Access RDS publicly | Not accessible |

## 8. Expected Outcome

- Web application is publicly accessible through the EC2 public endpoint.
- Apache serves the customized webpage.
- EC2 successfully connects to the private RDS MySQL instance.
- Customer records can be inserted and retrieved.
- RDS is deployed in private subnets.
- RDS public accessibility is disabled.
- Database access is restricted to the EC2 security group.

## 9. AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon RDS (MySQL)
- Internet Gateway
- Route Tables
- Public and Private Subnets
- Security Groups

---

**Project:** Web Application Deployment with Amazon RDS

**Participant:** Sanika Satish Yadav

**Competition Task:** TASK 1
