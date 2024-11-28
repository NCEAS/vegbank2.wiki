We want to be able to support a workflow for users to bulk upload new records, where the uploaded data refers to multiple related VegBank entities. In the general case, some of these entities may already exist in the database, and some may not. For example, imagine a user wants to upload a batch of _Plots_, each of which has an associated _Community Classification_ that refers to a specific _Community Type_. (Note that this example simplifies the VegBank data model, but it is illustrative for the purposes of this discussion.) From the database perspective, the _community classifications_ cannot be inserted until the associated _plots_ and _community types_ have been inserted.


# Option 1: Sequential Upload with References


**Summary:** User first uploads dependency records (e.g. Plots, then Community Types, or vice versa), then uploads records that refer to these entities (e.g., Community Classifications). In the simplest form of this implementation, it is always assumed that uploaded records are _new_ records to be inserted. In other words, the system is not responsible for determining whether an entity is already present in the database.

### Step 1: Upload Plots
User uploads all plots first.

**Request**
```
POST /plots/bulk
Content-Type: application/json
```
```json
{
  "plots": [
    {
      "plot_name": "Plot A",
      "location": "Coordinates or description"
    },
    {
      "plot_name": "Plot B",
      "location": "Coordinates or description"
    }
  ]
}
```
**Response**
```json
{
  "status": "success",
  "created_plots": {
    "Plot A": 123,
    "Plot B": 124
  }
}
```

### Step 2. Upload Community Types
User uploads new community types.

**Request**
```
POST /community_types/bulk
Content-Type: application/json
```
```json
{
  "community_types": [
    {
      "name": "Community Type 1",
      "description": "Description of community type"
    }
  ]
}
```
**Response**
```json
{
  "status": "success",
  "created_community_types": {
    "Community Type 1": 456
  }
}
```

### Step 3. Upload Community Classifications
User uploads Classifications referencing existing Plot and Community Type IDs. In the example below, both of the `plot_id`s, and one of the `community_type_id`s, were those returned in the responses above; the other `community_type_id` is one that already exists in the database.

**Request**
```
POST /community_classifications
Content-Type: application/json
```
```json
{
  "classifications": [
    {
      "plot_id": 123,
      "community_type_id": 456,
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-27"
    },
    {
      "plot_id": 124,
      "community_type_id": 444,
      "party_id": 3,
      "reference_id": 9,
      "classification_date": "2024-11-27"
    }
  ]
}
```
**Response**
```json
{
  "status": "success",
  "created_classifications": [
    {
      "classification_id": 789,
      "plot_id": 123,
      "community_type_id": 456
    }
  ]
}
```

**Pros:**
* Simple validation logic at each step.
* Clear separation of dependencies.

**Cons:**
* Requires multiple steps from the user.
* Users must look up the IDs of referenced entities, and/or extract IDs from newly created upstream entities, for reference in subsequent uploads.


## Option 2: Inline Upload with Temporary Identifiers


Enables one-step uploads while handling new and existing records dynamically. May be best if simplicity is key and user expertise varies?

* Users have full control and visibility over which records are intended as "new".
* System logic is simpler because it doesn’t need to infer whether a record is new -- it just processes the placeholders.
* Less risk of creating duplicate or incorrect records due to user error (e.g., typos in identifiers).

User's Responsibility:
* The user explicitly marks new records by using placeholders (e.g., `new_plot_1` or `new_type_1`) in their upload file.

System's Responsibility:
* The system interprets these placeholders as instructions to create new records. These are then mapped to real IDs for use in the subsequent processing.

**Workflow:**

1. User uploads all data in a single file (e.g., for Community Classifications), including temporary identifiers for new Plots and Community Types.
2. The system processes the upload in stages:
  a. Create new Plots and Community Types using temporary IDs.
  b. Map temporary IDs to real database IDs.
  c. Validate and create the Community Classifications using the mapped IDs.

**Example Request:**
```json
{[
  { 
  "plot_id": "new_plot_1",
  "community_type_id": "new_type_1",
  "party_id": 4,
  "reference_id": 12,
  "classification_date": 2024-11-27
  }, 
  { 
  "plot_id": "existing_plot_123",
  "community_type_id": "new_type_2",
  "party_id": 5,
  "reference_id": 13,
  "classification_date": 2024-11-28
  }
]}
```

**System Behavior:** If `plot_id` or `community_type_id` starts with `new_`, treat it as a new entry. Auto-create these records and return the final mappings in the response.

**Response:**
```json
{
  "status": "success",
  "new_records": {
    "plots": { "new_plot_1": 234 },
    "community_types": { "new_type_1": 567, "new_type_2": 568 }
  }
}
```

**Pros:**
* Streamlines the workflow to a single step for the user.
* Minimizes user burden in tracking database IDs.

**Cons:**
* More complex server-side processing and validation logic.
* Requires careful error handling to ensure partial failures don’t create inconsistent states.


## Option 3: Pre-Validation Workflow


Gives users detailed control and review around handling existing vs new references. May be best if validation and feedback are critical?

### Highlights

**Validation Step:**
* User uploads a file to the validation endpoint (e.g., `/community_classifications/validate`) including references to existing and/or new Plots and Community types.
* System validates the file and returns a report that:
  - Gives visibility into how new data interacts with the existing system.
  - Lists any unresolved references (e.g., plot_id or community_type_id not found) and potential issues before committing.
  - Identifies data that will be auto-created (e.g., new Plots, Community Types).

**Confirmation Step:**
3. User confirms the upload via a `commit` endpoint (e.g., /community_classifications/commit).
  - Allows users to finalize uploads with new record details explicitly defined.
  - Reduces chance of unintended data creation or duplication.

**Pros:**
* Provides users with clear feedback before committing data.
* Supports hybrid scenarios where both existing and new records are referenced.
**Cons:**
* Two-step workflow can add friction for users.

**Step 1: Validation request.** The user submits a data file to a `/community_classifications/validate` endpoint. This file contains references to both existing and potentially new records.

**Sample validation request**
```
POST /community_classifications/validate
Content-Type: application/json
```
```json
{
  "classifications": [
    {
      "plot_id": "123",
      "community_type_id": "456",
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-27"
    },
    {
      "plot_id": "new_plot_1",
      "community_type_id": "new_type_1",
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-28"
    }
  ]
}
```

**Step 2: Validation Response.** The system validates the data and returns a structured JSON response, showing:
* Resolved references.
* Unresolved references requiring user action.

**Sample validation response**
```json
{
  "status": "validation_complete",
  "results": {
    "unresolved_references": {
      "plots": [
        {
          "temp_id": "new_plot_1",
          "details": "No matching plot found in the database."
        }
      ],
      "community_types": [
        {
          "temp_id": "new_type_1",
          "details": "No matching community type found in the database."
        }
      ]
    },
    "resolved_references": {
      "plots": {
        "123": "Existing Plot Name"
      },
      "community_types": {
        "456": "Existing Community Type Name"
      },
      "parties": {
        "4": "Dr. Jane Doe"
      },
      "references": {
        "12": "Reference Title"
      }
    }
  },
  "suggested_actions": {
    "create_new": {
      "plots": [
        {
          "temp_id": "new_plot_1",
          "required_fields": ["plot_name", "location"]
        }
      ],
      "community_types": [
        {
          "temp_id": "new_type_1",
          "required_fields": ["name", "description"]
        }
      ]
    }
  }
}
```

**Step 3: Confirmation Request.** User reviews the validation results and confirms the creation of missing Plots and Community Types. The user updates the missing details for new records and submits the full dataset to the `/community_classifications/commit` endpoint.

**Sample confirmation request**
```
POST /community_classifications/commit
Content-Type: application/json
```
```json
{
  "new_records": {
    "plots": [
      {
        "temp_id": "new_plot_1",
        "plot_name": "New Plot Name",
        "location": "Coordinates or description"
      }
    ],
    "community_types": [
      {
        "temp_id": "new_type_1",
        "name": "New Community Name",
        "description": "Brief description"
      }
    ]
  },
  "classifications": [
    {
      "plot_id": "123",
      "community_type_id": "456",
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-27"
    },
    {
      "plot_id": "new_plot_1",
      "community_type_id": "new_type_1",
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-28"
    }
  ]
}
```


**Step 4: Confirmation Response.** The system processes the data, creates new records where necessary, and finalizes the upload.

**Sample confirmation response**
```json
{
  "status": "commit_success",
  "new_records": {
    "plots": {
      "new_plot_1": 789
    },
    "community_types": {
      "new_type_1": 910
    }
  },
  "processed_classifications": [
    {
      "classification_id": 1,
      "plot_id": 123,
      "community_type_id": 456,
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-27"
    },
    {
      "classification_id": 2,
      "plot_id": 789,
      "community_type_id": 910,
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-28"
    }
  ]
}
```

## Option 4: Dynamic Inference and Deduplication

May be best if API efficiency and automation are paramount?

**Workflow:**
1. Users upload all data in a single step.
2. The system dynamically infers whether references (e.g., `plot_id`, `community_type_id`) exist:
  - Matches references to existing records.
  - Creates new records for unmatched references.

**Server-Side Logic:**
1. Query the database for `plot_id` and `community_type_id` values in the upload file.
2. Deduplicate references to avoid creating duplicates.
3. Proceed to create new entries and associations.

**Pros:**
* Fully automated workflow.
* Simplifies user experience.

**Cons:**
* Risk of unintended creation of duplicates if reference fields aren’t cleanly validated.
* Relies heavily on high-performance database queries to avoid delays.

### Step 1. Bulk Upload Request

The user sends a bulk upload request. The request includes:
- Classifications referencing both existing and potentially new plots and community types.
- Inline details for new plots and community types to be created if they don’t already exist.

```
POST /community_classifications/bulk
Content-Type: application/json
```
```json
{
  "classifications": [
    {
      "plot": {
        "plot_id": "123"  // Existing plot
      },
      "community_type": {
        "community_type_id": "456" // Existing community type
      },
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-27"
    },
    {
      "plot": {
        "plot_id": null,
        "plot_name": "New Plot A", // New plot to be created
        "location": "Coordinates or description"
      },
      "community_type": {
        "community_type_id": null,
        "name": "New Community Type 1", // New community type to be created
        "description": "Description of new community type"
      },
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-28"
    }
  ]
}
```

### Step 2. Bulk Upload Response

The system processes the request, validates existing records, creates new records as needed, and links everything correctly.

```json
{
  "status": "success",
  "results": {
    "new_records": {
      "plots": [
        {
          "temp_id": null,
          "plot_name": "New Plot A",
          "new_plot_id": "789"
        }
      ],
      "community_types": [
        {
          "temp_id": null,
          "name": "New Community Type 1",
          "new_community_type_id": "910"
        }
      ]
    },
    "resolved_references": {
      "plots": {
        "123": "Existing Plot Name"
      },
      "community_types": {
        "456": "Existing Community Type Name"
      },
      "parties": {
        "4": "Dr. Jane Doe"
      },
      "references": {
        "12": "Reference Title"
      }
    },
    "processed_classifications": [
      {
        "classification_id": 1,
        "plot_id": 123,
        "community_type_id": 456,
        "party_id": 4,
        "reference_id": 12,
        "classification_date": "2024-11-27"
      },
      {
        "classification_id": 2,
        "plot_id": 789,
        "community_type_id": 910,
        "party_id": 4,
        "reference_id": 12,
        "classification_date": "2024-11-28"
      }
    ]
  }
}
```

**Note**: If the upload contains errors (e.g., missing required fields or invalid references), the system returns an error response with actionable feedback.

Here's another example, this time with errors

**Request (with missing fields)**
```json
{
  "classifications": [
    {
      "plot": {
        "plot_id": null,
        "plot_name": "New Plot A"
        // Missing location
      },
      "community_type": {
        "community_type_id": null,
        "name": "New Community Type 1",
        "description": "Description of new community type"
      },
      "party_id": 4,
      "reference_id": 12,
      "classification_date": "2024-11-28"
    }
  ]
}
```

**Error Response**
```json
{
  "status": "error",
  "errors": [
    {
      "field": "plot.location",
      "message": "Location is required for new plots."
    }
  ],
  "partial_results": {
    "resolved_references": {
      "community_types": {
        "456": "Existing Community Type Name"
      },
      "parties": {
        "4": "Dr. Jane Doe"
      },
      "references": {
        "12": "Reference Title"
      }
    }
  }
}
```
