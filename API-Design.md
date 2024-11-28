## Option 1: Sequential Upload with References

**Workflow:**
1. Upload new Plots via /plots/bulk.
2. Upload new Community Types via /community_types/bulk.
3. Upload Community Classifications via /community_classifications/bulk referencing plot_id and community_type_id from the previous steps.

**Pros:**
* Simple validation logic at each step.
* Clear separation of tasks and dependencies.
**Cons:**
* Requires multiple steps from the user.
* Users must track the IDs of newly created Plots and Community Types for reference in subsequent uploads.

## Option 2: Inline Upload with Temporary Identifiers

* Users have full control and visibility over which records are intended as "new".
* System logic is simpler because it doesn’t need to infer whether a record is new—it just processes the placeholders.
* Less risk of creating duplicate or incorrect records due to user error (e.g., typos in identifiers).

User's Responsibility:
* The user explicitly marks new records by using placeholders (e.g., new_plot_1 or new_type_1) in their upload file.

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

**System Behavior:** If plot_id or community_type_id starts with new_, treat it as a new entry. Auto-create these records and return the final mappings in the response.

**Response (JSON):**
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

Supports both existing and new references seamlessly in one upload cycle.:**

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
```json
POST /community_classifications/commit
Content-Type: application/json
``````json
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

**Workflow:**
1. Users upload all data in a single step.
2. The system dynamically infers whether references (e.g., plot_id, community_type_id) exist:
  - Matches references to existing records.
  - Creates new records for unmatched references.

**Server-Side Logic:**
1. Query the database for plot_id and community_type_id values in the upload file.
2. Deduplicate references to avoid creating duplicates.
3. Proceed to create new entries and associations.

**Pros:**
* Fully automated workflow.
* Simplifies user experience.
**Cons:**
* Risk of unintended creation of duplicates if reference fields aren’t cleanly validated.
* Relies heavily on high-performance database queries to avoid delays.

Recommendation
If simplicity is key and user expertise varies:
Use Option 2 (Inline Upload with Temporary Identifiers) to enable one-step uploads while handling new and existing records dynamically.
If validation and feedback are critical:
Use Option 3 (Pre-Validation Workflow) to give users detailed control and review.
If API efficiency and automation are paramount:
Use Option 4 (Dynamic Inference and Deduplication) for seamless processing.
