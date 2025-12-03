---
name: n8n-node-architect
description: "Generates n8n workflow code (JSON, JavaScript) for automation workflows. Use when: (1) User describes an n8n automation workflow or integration, (2) User requests 'create n8n workflow' or mentions n8n nodes, (3) Working with n8n function nodes, webhooks, or HTTP requests, (4) User needs JavaScript/JSON code for n8n automation, (5) Integrating APIs, databases, or services via n8n, (6) User mentions workflow automation with n8n."
---

# n8n Node Architect

## Overview

Generates production-ready JSON workflow definitions and JavaScript code for n8n function nodes based on workflow logic descriptions.

## Workflow

### 1. Understand Requirements
User describes workflow logic:
- **Trigger**: What starts the workflow? (webhook, schedule, manual, email, etc.)
- **Data source**: Where does data come from? (API, database, form, file, etc.)
- **Processing**: What transformations are needed?
- **Actions**: What should happen? (send email, update database, create ticket, etc.)
- **Conditions**: Any branching logic?
- **Error handling**: What happens on failure?

### 2. Identify Node Types Needed

Common n8n nodes:

| Node Type | Use Case |
|-----------|----------|
| Webhook | Receive HTTP requests |
| Schedule Trigger | Time-based execution (cron) |
| HTTP Request | Call external APIs |
| Function | Custom JavaScript logic |
| IF | Conditional branching |
| Switch | Multiple condition routing |
| Set | Transform/set variables |
| Code | Complex JavaScript operations |
| Email (SMTP/IMAP) | Send/receive email |
| Database (Postgres, MySQL, etc.) | Database operations |
| Spreadsheet (Google Sheets, Excel) | Spreadsheet operations |
| Merge | Combine data from multiple sources |
| Split in Batches | Process large datasets |

### 3. Design Workflow Flow

Map out node sequence:

```
[Webhook] → [HTTP Request: Get Data] → [Function: Transform] → [IF: Check Status]
                                                                  ├─ True → [Email: Send Alert]
                                                                  └─ False → [Set: Log Only]
```

### 4. Generate Function Node JavaScript

Function nodes require specific n8n syntax:

#### Basic Function Node Template
```javascript
// Access input data
const items = $input.all();

// Process items
const outputItems = items.map(item => {
  // Get data from previous node
  const data = item.json;

  // Your transformation logic here
  const transformed = {
    // New/modified fields
    field1: data.originalField,
    field2: someTransformation(data.value),
    // Keep original data if needed
    ...data
  };

  return {
    json: transformed
  };
});

// Return processed items
return outputItems;
```

#### Common Patterns

**Filter items**:
```javascript
const items = $input.all();

return items.filter(item => {
  const data = item.json;
  // Keep only items matching condition
  return data.status === 'active' && data.amount > 1000;
});
```

**Aggregate data**:
```javascript
const items = $input.all();

const total = items.reduce((sum, item) => {
  return sum + item.json.amount;
}, 0);

return [{
  json: {
    total: total,
    count: items.length,
    average: total / items.length
  }
}];
```

**API data transformation**:
```javascript
const items = $input.all();

return items.map(item => {
  const raw = item.json;

  return {
    json: {
      id: raw.data.id,
      name: `${raw.data.first_name} ${raw.data.last_name}`,
      email: raw.data.email,
      created: new Date(raw.data.created_at).toISOString(),
      // Custom calculations
      isPremium: raw.data.tier === 'premium',
      daysSinceCreated: Math.floor(
        (Date.now() - new Date(raw.data.created_at)) / (1000 * 60 * 60 * 24)
      )
    }
  };
});
```

**Date/time operations**:
```javascript
const items = $input.all();

return items.map(item => {
  const data = item.json;
  const eventDate = new Date(data.event_timestamp);

  return {
    json: {
      ...data,
      formattedDate: eventDate.toLocaleDateString('en-US'),
      dayOfWeek: eventDate.toLocaleDateString('en-US', { weekday: 'long' }),
      isWeekend: [0, 6].includes(eventDate.getDay()),
      hoursAgo: Math.floor((Date.now() - eventDate) / (1000 * 60 * 60))
    }
  };
});
```

**Error handling**:
```javascript
const items = $input.all();

return items.map(item => {
  try {
    const data = item.json;

    // Risky operation
    const result = JSON.parse(data.jsonString);

    return {
      json: {
        success: true,
        data: result
      }
    };
  } catch (error) {
    return {
      json: {
        success: false,
        error: error.message,
        originalData: item.json
      }
    };
  }
});
```

### 5. Generate Workflow JSON

Complete n8n workflow structure:

```json
{
  "name": "Workflow Name",
  "nodes": [
    {
      "parameters": {},
      "name": "When clicking \"Test workflow\"",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "url": "https://api.example.com/data",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "options": {}
      },
      "name": "HTTP Request",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [460, 300],
      "credentials": {
        "httpHeaderAuth": {
          "id": "1",
          "name": "API Key"
        }
      }
    },
    {
      "parameters": {
        "functionCode": "const items = $input.all();\n\nreturn items.map(item => ({\n  json: {\n    ...item.json,\n    processed: true\n  }\n}));"
      },
      "name": "Process Data",
      "type": "n8n-nodes-base.function",
      "typeVersion": 1,
      "position": [680, 300]
    }
  ],
  "connections": {
    "When clicking \"Test workflow\"": {
      "main": [
        [
          {
            "node": "HTTP Request",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "HTTP Request": {
      "main": [
        [
          {
            "node": "Process Data",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### 6. Provide Usage Instructions

```markdown
## Implementation Steps

1. **Create new workflow** in n8n
2. **Import JSON**: Click menu → Import from File → paste JSON above
3. **Configure credentials**: Set up API keys, database connections as needed
4. **Test workflow**: Click "Execute Workflow" button
5. **Activate**: Toggle "Active" switch when ready

## Required Credentials
- [ ] {{API name}}: Create HTTP Header Auth credential with key "{{header-name}}"
- [ ] {{Database}}: Configure database connection
- [ ] {{Service}}: OAuth2 or API key setup

## Workflow Variables
You can customize these in the workflow:
- **URL**: {{api-endpoint}}
- **Schedule**: {{cron-expression}}
- **Filters**: Modify IF node conditions
```

## Common Workflow Patterns

### Pattern 1: API to Database
```
[Schedule] → [HTTP Request: Fetch API] → [Function: Transform] → [Database: Insert]
```

**Function node**:
```javascript
const items = $input.all();

return items[0].json.results.map(record => ({
  json: {
    external_id: record.id,
    name: record.name,
    status: record.status,
    synced_at: new Date().toISOString()
  }
}));
```

### Pattern 2: Webhook to Email Alert
```
[Webhook] → [Function: Validate] → [IF: Check Threshold] → [Email: Alert]
```

**Function node (validation)**:
```javascript
const items = $input.all();

return items.map(item => {
  const data = item.json;

  return {
    json: {
      isValid: data.amount && data.email && data.amount > 0,
      amount: parseFloat(data.amount) || 0,
      email: data.email?.trim() || '',
      rawData: data
    }
  };
});
```

### Pattern 3: Data Enrichment
```
[Trigger] → [Split in Batches] → [HTTP Request: Enrich] → [Function: Merge] → [Database: Update]
```

**Function node (merge)**:
```javascript
const items = $input.all();

return items.map(item => {
  const original = item.json.original;
  const enriched = item.json.enrichment;

  return {
    json: {
      id: original.id,
      ...original,
      additionalData: enriched,
      enrichedAt: new Date().toISOString()
    }
  };
});
```

### Pattern 4: Error Handling with Retry
```
[Trigger] → [HTTP Request] → [IF: Success?]
                              ├─ Yes → [Continue]
                              └─ No → [Wait] → [HTTP Request: Retry]
```

## Advanced Code Node Examples

### Parse and validate JSON
```javascript
const items = $input.all();

return items.map(item => {
  const data = item.json;
  let parsed = null;
  let isValid = false;
  let error = null;

  try {
    parsed = JSON.parse(data.jsonString);
    // Validate structure
    isValid = parsed.hasOwnProperty('required_field');
  } catch (e) {
    error = e.message;
  }

  return {
    json: {
      ...data,
      parsed: parsed,
      isValid: isValid,
      parseError: error
    }
  };
});
```

### Batch API requests
```javascript
const items = $input.all();

// Batch items into groups of 10
const batchSize = 10;
const batches = [];

for (let i = 0; i < items.length; i += batchSize) {
  batches.push(items.slice(i, i + batchSize));
}

return batches.map((batch, index) => ({
  json: {
    batchNumber: index + 1,
    totalBatches: batches.length,
    items: batch.map(item => item.json)
  }
}));
```

### Generate dynamic dates
```javascript
const items = $input.all();

const today = new Date();
const dates = {
  today: today.toISOString().split('T')[0],
  yesterday: new Date(today - 24*60*60*1000).toISOString().split('T')[0],
  lastWeek: new Date(today - 7*24*60*60*1000).toISOString().split('T')[0],
  firstOfMonth: new Date(today.getFullYear(), today.getMonth(), 1).toISOString().split('T')[0],
  lastMonth: new Date(today.getFullYear(), today.getMonth() - 1, 1).toISOString().split('T')[0]
};

return [{
  json: dates
}];
```

## n8n-Specific Features

### Access environment variables
```javascript
const apiKey = $env.API_KEY;
const baseUrl = $env.BASE_URL;
```

### Access workflow data
```javascript
// Get data from specific node
const previousNodeData = $node["Node Name"].json;

// Get all items from all nodes
const allData = $input.all();

// Get workflow ID
const workflowId = $workflow.id;

// Get execution ID
const executionId = $execution.id;
```

### Use credentials in Code node
```javascript
// Get stored credentials
const credentials = await this.getCredentials('credentialType');
const apiKey = credentials.apiKey;
```

## Output Format

```markdown
## n8n Workflow: {{Name}}

### Description
{{What this workflow does}}

### Trigger
{{How workflow starts}}

### Workflow Logic
{{Step-by-step description}}

### Function Node Code

​```javascript
{{Complete, ready-to-paste JavaScript}}
​```

### Complete Workflow JSON

​```json
{{Complete n8n workflow JSON - ready to import}}
​```

### Setup Instructions
1. {{Step 1}}
2. {{Step 2}}
3. {{Configure credentials}}

### Required Credentials
- {{Credential type 1}}: {{Instructions}}
- {{Credential type 2}}: {{Instructions}}

### Testing
{{How to test the workflow}}

### Expected Output
{{What the workflow produces}}
```

## Best Practices

- ✅ Always return array of objects with `json` property
- ✅ Use `$input.all()` to get all items
- ✅ Handle errors with try/catch
- ✅ Keep original data when possible (`...data`)
- ✅ Use descriptive variable names
- ✅ Add comments for complex logic
- ✅ Test with sample data before deploying
- ❌ Don't use `console.log()` (use Set node to debug)
- ❌ Don't modify `items` array directly
- ❌ Don't assume single item (always handle arrays)

Code should be immediately copy-pasteable into n8n with no modifications needed.
