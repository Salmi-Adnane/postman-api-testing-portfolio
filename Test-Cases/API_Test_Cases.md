# API Test Cases – JSONPlaceholder

## Project Information

| Field | Details |
|---|---|
| Project | Postman API Testing |
| API | JSONPlaceholder |
| Tool | Postman |
| Total Test Cases | 5 |

## Test Cases

### TC_API_001 – Get All Posts

- **Method:** GET
- **Endpoint:** `/posts`
- **Expected Status:** 200 OK
- **Validations:**
  - Response status is 200.
  - Response body contains an array of posts.
- **Assertions:** 2
- **Result:** Passed

### TC_API_002 – Get Post By ID

- **Method:** GET
- **Endpoint:** `/posts/1`
- **Expected Status:** 200 OK
- **Validations:**
  - Response status is 200.
  - Post ID equals 1.
  - Title is a non-empty string.
  - Body is a non-empty string.
- **Assertions:** 4
- **Result:** Passed

### TC_API_003 – Create New Post

- **Method:** POST
- **Endpoint:** `/posts`
- **Expected Status:** 201 Created
- **Validations:**
  - Response status is 201.
  - Response title is correct.
  - Response body is correct.
  - User ID equals 1.
  - Response contains an ID.
- **Assertions:** 5
- **Result:** Passed

### TC_API_004 – Update Existing Post

- **Method:** PUT
- **Endpoint:** `/posts/1`
- **Expected Status:** 200 OK
- **Validations:**
  - Response status is 200.
  - Post ID equals 1.
  - Updated title is correct.
  - Updated body is correct.
  - User ID equals 1.
- **Assertions:** 5
- **Result:** Passed

### TC_API_005 – Delete Post

- **Method:** DELETE
- **Endpoint:** `/posts/1`
- **Expected Status:** 200 OK
- **Validations:**
  - Response status is 200.
  - Response body is an empty JSON object.
- **Assertions:** 2
- **Result:** Passed

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 5 |
| Passed | 5 |
| Failed | 0 |
| Total Assertions | 18 |
| Passed Assertions | 18 |
| Failed Assertions | 0 |
| Pass Rate | 100% |
