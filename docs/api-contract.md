# API Contract



## 1. Overview



This API validates departmental circulars using a local Ollama model and stores the validation results in a PostgreSQL database.



It provides endpoints to submit circulars for validation and retrieve previously saved records.



## 2. Base URL



http://127.0.0.1:8000



## 3. POST /api/v1/validate



**Purpose:** Validate a departmental circular and save the result.



**Method:** POST



**Request Body (JSON):**



| Field | Type | Constraints |

|---|---|---|

| department | string | 2-20 characters; allowed values: CSE, ECE, MECH, CIVIL, ADMIN, EXAM |

| title | string | 3-200 characters |

| body | string | 10-5000 characters |



**Success Response:** 201 Created



**Response Fields:**

- id

- department

- title

- body

- is_valid

- category

- summary

- issues

- created_at



## 4. GET /api/v1/records



**Purpose:** Retrieve previously saved circular validation records.



**Method:** GET



**Query Parameters:**



| Parameter | Type | Default | Constraint |

|---|---|---|---|

| department | string | None | Optional department filter |

| limit | integer | 20 | 1-100 |

| offset | integer | 0 | Must be >= 0 |



**Success Response:** 200 OK



**Response:** List of CircularRecordResponse objects.



## 5. HTTP Status Codes



| Status Code | Meaning | When It Occurs |

|---|---|---|

| 200 | OK | Records retrieved successfully |

| 201 | Created | Circular validated and saved |

| 400 | Bad Request | Unsupported department, invalid business rules, or invalid query parameters |

| 422 | Unprocessable Entity | Invalid request data or LLM response error |

| 504 | Gateway Timeout | Ollama request timed out |



## 6. Error Response Format



The API returns errors in JSON format.



**Business rule and application errors:**



    {

      "detail": "Error description"

    }



**Request validation errors (422):**



    {

      "detail": [

        {

          "loc": ["body", "field_name"],

          "msg": "Error description",

          "type": "validation_error"

        }

      ]

    }



Note: The validation error details shown above are illustrative. Actual error messages and types depend on the validation failure.



