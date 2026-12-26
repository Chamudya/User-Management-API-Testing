# API Test Cases – User Management API

## Project Information
- **Project:** User Management API Testing
- **Tool:** Postman
- **API:** JSONPlaceholder
- **Base URL:** https://jsonplaceholder.typicode.com

---

## TC01 – GET: Retrieve User Details

**URL:** `/users/1`

**Objective:** Verify that existing user details can be retrieved.

**Steps:**
1. Select GET method.
2. Enter the API URL.
3. Click Send.
4. Check the response body.

**Expected Result:** User details should be displayed.

**Expected Status Code:** 200 OK

---

## TC02 – POST: Create New User

**URL:** `/users`

**Objective:** Verify that a new user can be created.

**Request Body:**
```json
{
  "name": "Test User",
  "username": "testuser",
  "email": "testuser@gmail.com"
}
```

**Steps:**
1. Select POST method.
2. Enter the API URL.
3. Select Body → raw → JSON.
4. Enter user details.
5. Click Send.

**Expected Result:** User details and generated ID should be returned.

**Expected Status Code:** 201 Created

---

## TC03 – PUT: Update Complete User Details

**URL:** `/users/1`

**Objective:** Verify that complete user information can be updated.

**Steps:**
1. Select PUT method.
2. Enter the API URL.
3. Enter updated user details in the request body.
4. Click Send.

**Expected Result:** Updated user details should be returned.

**Expected Status Code:** 200 OK

---

## TC04 – PATCH: Update Specific User Details

**URL:** `/users/1`

**Objective:** Verify that specific user information can be updated.

**Request Body:**
```json
{
  "email": "newemail@gmail.com"
}
```

**Steps:**
1. Select PATCH method.
2. Enter the API URL.
3. Add the updated email in the request body.
4. Click Send.

**Expected Result:** Updated email should be returned.

**Expected Status Code:** 200 OK

---

## TC05 – DELETE: Delete User

**URL:** `/users/1`

**Objective:** Verify that a user can be deleted.

**Steps:**
1. Select DELETE method.
2. Enter the API URL.
3. Click Send.
4. Check the response.

**Expected Result:** Successful deletion response.

**Expected Status Code:** 200 OK

---

## TC06 – HEAD: Retrieve Response Headers

**URL:** `/users/1`

**Objective:** Verify that response headers can be retrieved without a response body.

**Steps:**
1. Select HEAD method.
2. Enter the API URL.
3. Click Send.
4. Check the response headers.

**Expected Result:** Response headers should be returned without a response body.

**Expected Status Code:** 200 OK

---

## TC07 – OPTIONS: Check Supported HTTP Methods

**URL:** `/users/1`

**Objective:** Check which HTTP methods are supported by the API endpoint.

**Steps:**
1. Select OPTIONS method.
2. Enter the API URL.
3. Click Send.
4. Check the response headers.

**Expected Result:** The server should provide information about supported HTTP methods, if configured.

**Expected Status Code:** Verify the actual response; it may vary depending on server configuration.

---

## Conclusion

Seven HTTP methods were tested using Postman to understand API request execution, response validation and HTTP status codes.

**Note:** JSONPlaceholder is a simulated testing API. Data changes are not permanently saved.