# API Testing – Test Results

## Project: User Management API Testing

**Testing Tool:** Postman  
**API:** JSONPlaceholder  
**Base URL:** https://jsonplaceholder.typicode.com

## 1. Test Execution Summary

| Test ID | HTTP Method | Test Scenario | Expected Status |
|---|---|---|---|
| TC01 | GET | Retrieve User Details | 200 OK |
| TC02 | POST | Create New User | 201 Created |
| TC03 | PUT | Update Complete User Details | 200 OK |
| TC04 | PATCH | Update Specific User Details | 200 OK |
| TC05 | DELETE | Delete User | 200 OK |
| TC06 | HEAD | Retrieve Response Headers | 200 OK |
| TC07 | OPTIONS | Check Supported HTTP Methods | Verify actual response |

## 2. Test Results

| Test ID | HTTP Method | Test Result |
|---|---|---|
| TC01 | GET | PASS |
| TC02 | POST | PASS |
| TC03 | PUT | FAIL |
| TC04 | PATCH | PASS |
| TC05 | DELETE | PASS |
| TC06 | HEAD | PASS |
| TC07 | OPTIONS | PASS |

**Total Test Cases:** 7  
**Passed:** 6  
**Failed:** 1  
**Pass Rate:** 85.71%

## 3. Failed Test Analysis

### TC03 – PUT Method

**Test Scenario:** Update Complete User Details

**Expected Result:**
- Status code: 200 OK
- Updated user information should be returned.

**Actual Result:**
- Status code: 404 Not Found
- User name validation also failed because the expected response property was undefined.

**Test Status:** FAIL

**Possible Areas to Investigate:**
- Request URL
- HTTP method
- Request body
- Response validation script

**Retest Result:** Not yet confirmed.

## 4. Testing Activities

- Created a Postman collection for User Management API Testing.
- Tested seven HTTP methods: GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS.
- Validated API response status codes.
- Checked JSON response data.
- Executed automated test scripts.
- Identified and documented a failed PUT request.

## 5. Conclusion

The User Management API Testing project was completed using Postman.

A total of seven test cases were executed. Six test cases passed successfully, while one test case (PUT) failed.

This project provided practical experience in REST API testing, HTTP methods, response validation, status codes and automated test scripts.

**Note:** JSONPlaceholder is a simulated REST API. Data modifications are not permanently stored.