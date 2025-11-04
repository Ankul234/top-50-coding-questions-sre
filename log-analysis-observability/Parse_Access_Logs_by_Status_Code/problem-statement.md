# 🧩 Problem 1 — Parse Access Logs by Status Code

**Difficulty:** 🟢 Easy  
**Category:** Log Analysis & Observability  
**Estimated Time:** 20–30 minutes  

---

## 📝 Problem Description

You are working as a **Site Reliability Engineer (SRE)** for a production web service that generates logs in the **Apache Common Log Format**.  
Your task is to write a **Python script** that parses this log file and counts how many requests were served for each HTTP status code (e.g., 200, 404, 500).

This helps the SRE team monitor the ratio of successful vs failed requests and quickly identify spikes in errors.

---

## 📥 Input Format

You are given a plain text file (e.g., `access.log`) where each line represents a single HTTP request in the following format:


Each field represents:
- **IP Address:** client address making the request  
- **Timestamp:** date and time of the request  
- **Request:** HTTP method, resource, and version  
- **Status Code:** HTTP response code (e.g., 200, 404, 500)  
- **Bytes:** number of bytes transferred  

---

### 📄 Example Log File (`datasets/sample_access_log.txt`)

192.168.1.10 - - [03/Nov/2025:09:32:01 +0000] "GET /index.html HTTP/1.1" 200 2326
192.168.1.12 - - [03/Nov/2025:09:33:15 +0000] "POST /login HTTP/1.1" 403 723
192.168.1.15 - - [03/Nov/2025:09:33:47 +0000] "GET /favicon.ico HTTP/1.1" 404 209
192.168.1.10 - - [03/Nov/2025:09:35:22 +0000] "GET /home HTTP/1.1" 200 1024
192.168.1.11 - - [03/Nov/2025:09:36:41 +0000] "GET /api/users HTTP/1.1" 500 932
192.168.1.12 - - [03/Nov/2025:09:37:18 +0000] "GET /login HTTP/1.1" 200 450
192.168.1.15 - - [03/Nov/2025:09:38:05 +0000] "GET /favicon.ico HTTP/1.1" 404 301
192.168.1.10 - - [03/Nov/2025:09:38:55 +0000] "GET /contact HTTP/1.1" 200 876
192.168.1.11 - - [03/Nov/2025:09:39:44 +0000] "GET /api/status HTTP/1.1" 500 902
192.168.1.12 - - [03/Nov/2025:09:40:11 +0000] "POST /login HTTP/1.1" 403 712
---

## 📤 Output Format

Print the count of requests for each HTTP status code, sorted by ascending status code.

### Example Output

200: 4
403: 2
404: 2
500: 2