PortSwigger Lab Report

Lab 
SQL injection vulnerability in WHERE clause allowing retrieval of hidden data


1. Lab Description
 This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products. 

2. Vulnerability Type
- **Type** SQL Injection
- **OWASP Top 10 Category:** 

## 3. Root Cause
The application directly inserts user input Category into a WHERE query without any sanitization meaning user can change the input to ignore the condition and extract extra infomation

## 4. Steps to Reproduce
-Use Burp to intercept the GET request when picking a category and send to repeater
-Change the category field to something like  Gifts'-- or other SQLi payloads
-See that the respose now has more products than original
![alt text](image-1.png)


## 5. Proof of Concept (PoC) Payload
Gifts'--
Gifts'+OR+1=1--
Gifts'+AND+released=1


## 6. Result
-The page now loads more than released products of that category and now also show unreleased products

## 7. Impact
-The vulnerability allows attackers to bypass intended restrictions
-As a result, the attacker can access hidden or unreleased products

## 8. Mitigation / Recommendation
- parameterized queries, input validation, escaping output, etc
- *(Optional: Any additional security measures or monitoring recommendations.)*

## 10. References
- [OWASP Reference]
- [PortSwigger Lab Link]
