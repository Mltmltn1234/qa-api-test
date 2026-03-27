# Test Scenarios - JSONPlaceholder API

**Endpoint:** `https://jsonplaceholder.typicode.com/posts`

## 1. GET All Posts
* **Scenario:** Validate that the API returns a list of all posts.
* **Positive Test Case:**
    * Send GET request to `/posts`.
    * Verify status code is 200 OK.
    * Verify that the response body is an array of objects.
* **Structure Validation:**
    * Check if each object contains `userId`, `id`, `title`, and `body`.

## 2. GET Post by ID
* **Scenario:** Validate that the API returns the correct post data for a specific ID.
* **Positive Test Case:**
    * Send GET request to `/posts/1`.
    * Verify status code is 200 OK.
    * Verify that the `id` in the response is exactly 1.
* **Negative Test Case:**
    * Send GET request to `/posts/9999` (ID does not exist).
    * Verify status code is 404 Not Found.

## 3. POST Create Post
* **Scenario:** Validate that a new post can be created successfully.
* **Positive Test Case:**
    * Send POST request to `/posts` with a valid JSON body (title, body, userId).
    * Verify status code is 201 Created.
    * Verify that the response contains the data sent (e.g., matching title).
* **Edge/Negative Case:**
    * Send POST request with empty body or missing required fields.
    * Check if the API handles validation or returns a default response.

    Tidak ditemukan bug fungsional selama pengujian