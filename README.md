# API Security Risk Analysis

## Overview
API security risk analysis completed using Postman. The project documents endpoint testing, security observations, and remediation recommendations.

## Tools
- Postman
- GitHub
- JSONPlaceholder API

## Endpoints Tested

### 1. Valid endpoint
`GET https://jsonplaceholder.typicode.com/posts/1`

**Expected/observed result:** `200 OK`

The endpoint returned a successful response and the Postman test for status code 200 passed.

### 2. Invalid/non-existent endpoint
`GET https://jsonplaceholder.typicode.com/posts/9999`

**Observed result:** `404 Not Found`

This demonstrates the API correctly rejects a request for a resource that does not exist.

## Security Observations
- Endpoint behavior was verified for both a valid resource and a non-existent resource.
- Status-code validation was performed using Postman test scripts.
- API responses and headers were reviewed as part of the assessment.
- Further security hardening should include authentication/authorization where required, input validation, rate limiting, secure error handling, and monitoring.

## Evidence

### Successful endpoint — 200 OK
![Postman 200 OK](Postman_GET_posts_1_200_OK.png)

### Invalid endpoint — 404 Not Found
![Postman 404 Not Found](Postman_GET_posts_9999_404_Not_Found.png)

### Detailed Report
[API Security Risk Analysis Report](Harsh_Raj_API_Security_Risk_Analysis_Task_3.pdf)

## Conclusion
The tested endpoints behaved as expected for valid and invalid resource requests. The assessment provides a basic API security testing record and identifies recommended controls for production APIs.
