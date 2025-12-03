---
name: api-bridge-builder
description: "Generates Python code to interact with APIs from documentation. Use when: (1) User provides API documentation URL or text, (2) User requests 'write Python code to call this API' or 'create API wrapper', (3) Working with REST APIs, webhooks, or web services, (4) User mentions specific APIs (Kalshi, Stripe, OpenAI, etc.), (5) Need to integrate external services via HTTP requests, (6) Converting API docs to working Python requests code."
---

# API Bridge Builder

## Overview

Reads API documentation and generates production-ready Python code using `requests` library to interact with the API, including authentication, error handling, and response parsing.

## Workflow

### 1. Analyze API Documentation
Extract from docs:
- **Base URL**: `https://api.example.com/v1`
- **Authentication method**: API key, OAuth, Bearer token, Basic Auth
- **Endpoints**: Available routes and methods (GET, POST, PUT, DELETE)
- **Required parameters**: Path params, query params, headers, body
- **Response format**: JSON structure, status codes
- **Rate limits**: Requests per minute/hour
- **Error responses**: Error codes and formats

### 2. Design Wrapper Class

Create Python class with methods for each logical API operation:

```python
class ExampleAPI:
    """Wrapper for Example API.

    Docs: https://docs.example.com/api
    """

    def __init__(self, api_key: str, base_url: str = "https://api.example.com/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.session = requests.Session()
        self.session.headers.update({
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        })

    def _request(self, method: str, endpoint: str, **kwargs):
        """Internal method for making requests with error handling."""
        url = f"{self.base_url}/{endpoint}"

        try:
            response = self.session.request(method, url, **kwargs)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.HTTPError as e:
            # Handle API-specific errors
            self._handle_error(e.response)
        except requests.exceptions.RequestException as e:
            raise Exception(f"Request failed: {e}")

    def _handle_error(self, response):
        """Parse and raise API-specific errors."""
        try:
            error_data = response.json()
            error_msg = error_data.get('message', 'Unknown error')
        except:
            error_msg = response.text

        raise Exception(f"API Error ({response.status_code}): {error_msg}")
```

### 3. Implement Endpoint Methods

For each API endpoint, create a method:

#### GET Request (Retrieve Data)
```python
def get_resource(self, resource_id: str) -> dict:
    """Get a specific resource by ID.

    Args:
        resource_id: The unique identifier for the resource

    Returns:
        dict: Resource data

    Raises:
        Exception: If resource not found or request fails

    Example:
        >>> api = ExampleAPI(api_key="your-key")
        >>> resource = api.get_resource("abc123")
        >>> print(resource['name'])
    """
    endpoint = f"resources/{resource_id}"
    return self._request("GET", endpoint)
```

#### GET with Query Parameters
```python
def list_resources(
    self,
    status: str = None,
    limit: int = 100,
    offset: int = 0
) -> list[dict]:
    """List resources with optional filtering.

    Args:
        status: Filter by status (e.g., 'active', 'pending')
        limit: Maximum number of results (default 100, max 1000)
        offset: Number of results to skip for pagination

    Returns:
        list[dict]: List of resource objects
    """
    params = {
        "limit": limit,
        "offset": offset
    }
    if status:
        params["status"] = status

    endpoint = "resources"
    response = self._request("GET", endpoint, params=params)
    return response.get('data', [])
```

#### POST Request (Create Resource)
```python
def create_resource(
    self,
    name: str,
    description: str = None,
    metadata: dict = None
) -> dict:
    """Create a new resource.

    Args:
        name: Resource name (required)
        description: Optional description
        metadata: Optional metadata dictionary

    Returns:
        dict: Created resource with ID
    """
    data = {
        "name": name
    }
    if description:
        data["description"] = description
    if metadata:
        data["metadata"] = metadata

    endpoint = "resources"
    return self._request("POST", endpoint, json=data)
```

#### PUT/PATCH Request (Update Resource)
```python
def update_resource(self, resource_id: str, **updates) -> dict:
    """Update an existing resource.

    Args:
        resource_id: Resource identifier
        **updates: Fields to update (name, description, etc.)

    Returns:
        dict: Updated resource
    """
    endpoint = f"resources/{resource_id}"
    return self._request("PATCH", endpoint, json=updates)
```

#### DELETE Request
```python
def delete_resource(self, resource_id: str) -> bool:
    """Delete a resource.

    Args:
        resource_id: Resource identifier

    Returns:
        bool: True if successful
    """
    endpoint = f"resources/{resource_id}"
    self._request("DELETE", endpoint)
    return True
```

### 4. Handle Authentication Patterns

#### API Key in Header
```python
self.session.headers.update({
    "X-API-Key": api_key
})
```

#### Bearer Token
```python
self.session.headers.update({
    "Authorization": f"Bearer {token}"
})
```

#### Basic Auth
```python
from requests.auth import HTTPBasicAuth

self.session.auth = HTTPBasicAuth(username, password)
```

#### OAuth 2.0
```python
def _get_oauth_token(self, client_id: str, client_secret: str) -> str:
    """Obtain OAuth access token."""
    token_url = f"{self.base_url}/oauth/token"
    data = {
        "grant_type": "client_credentials",
        "client_id": client_id,
        "client_secret": client_secret
    }
    response = requests.post(token_url, data=data)
    response.raise_for_status()
    return response.json()["access_token"]

def __init__(self, client_id: str, client_secret: str):
    self.token = self._get_oauth_token(client_id, client_secret)
    self.session.headers.update({
        "Authorization": f"Bearer {self.token}"
    })
```

### 5. Add Pagination Support

```python
def list_all_resources(self, **filters) -> list[dict]:
    """Retrieve all resources using pagination.

    Args:
        **filters: Filtering parameters

    Returns:
        list[dict]: All resources (handles pagination automatically)
    """
    all_resources = []
    offset = 0
    limit = 100

    while True:
        batch = self.list_resources(
            offset=offset,
            limit=limit,
            **filters
        )

        if not batch:
            break

        all_resources.extend(batch)
        offset += limit

        # Stop if we got fewer results than limit (last page)
        if len(batch) < limit:
            break

    return all_resources
```

### 6. Add Rate Limiting

```python
import time
from functools import wraps

def rate_limit(calls_per_second: int = 10):
    """Decorator to rate limit API calls."""
    min_interval = 1.0 / calls_per_second
    last_call = [0.0]

    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            elapsed = time.time() - last_call[0]
            if elapsed < min_interval:
                time.sleep(min_interval - elapsed)
            last_call[0] = time.time()
            return func(*args, **kwargs)
        return wrapper
    return decorator

# Apply to _request method
@rate_limit(calls_per_second=10)
def _request(self, method: str, endpoint: str, **kwargs):
    # ... existing code
```

## Complete Example: Kalshi API

```python
"""
Kalshi API Wrapper
Docs: https://docs.kalshi.com/
"""

import requests
from typing import Optional, List, Dict
from datetime import datetime

class KalshiAPI:
    """Client for Kalshi prediction market API."""

    BASE_URL = "https://trading-api.kalshi.com/trade-api/v2"

    def __init__(self, email: str, password: str):
        """Initialize and authenticate.

        Args:
            email: Kalshi account email
            password: Kalshi account password
        """
        self.session = requests.Session()
        self.session.headers.update({
            "Content-Type": "application/json"
        })
        self._login(email, password)

    def _login(self, email: str, password: str):
        """Authenticate and store token."""
        url = f"{self.BASE_URL}/login"
        data = {
            "email": email,
            "password": password
        }
        response = requests.post(url, json=data)
        response.raise_for_status()

        token = response.json()["token"]
        self.session.headers.update({
            "Authorization": f"Bearer {token}"
        })

    def _request(self, method: str, endpoint: str, **kwargs) -> dict:
        """Make authenticated request."""
        url = f"{self.BASE_URL}/{endpoint}"
        response = self.session.request(method, url, **kwargs)

        try:
            response.raise_for_status()
            return response.json()
        except requests.exceptions.HTTPError:
            error = response.json().get('error', 'Unknown error')
            raise Exception(f"Kalshi API Error: {error}")

    def get_markets(
        self,
        status: Optional[str] = None,
        series_ticker: Optional[str] = None,
        limit: int = 100
    ) -> List[Dict]:
        """Get list of markets.

        Args:
            status: Filter by status ('open', 'closed', 'settled')
            series_ticker: Filter by series ticker
            limit: Max results (default 100)

        Returns:
            List of market objects
        """
        params = {"limit": limit}
        if status:
            params["status"] = status
        if series_ticker:
            params["series_ticker"] = series_ticker

        response = self._request("GET", "markets", params=params)
        return response.get("markets", [])

    def get_market(self, ticker: str) -> Dict:
        """Get specific market by ticker.

        Args:
            ticker: Market ticker (e.g., "INXD-24JAN01-T4200")

        Returns:
            Market details
        """
        response = self._request("GET", f"markets/{ticker}")
        return response["market"]

    def create_order(
        self,
        ticker: str,
        side: str,
        quantity: int,
        price: int,
        order_type: str = "limit"
    ) -> Dict:
        """Place an order.

        Args:
            ticker: Market ticker
            side: 'yes' or 'no'
            quantity: Number of contracts
            price: Price in cents (1-99)
            order_type: 'limit' or 'market'

        Returns:
            Order confirmation
        """
        data = {
            "ticker": ticker,
            "side": side,
            "quantity": quantity,
            "type": order_type
        }
        if order_type == "limit":
            data["price"] = price

        response = self._request("POST", "orders", json=data)
        return response["order"]

    def get_positions(self) -> List[Dict]:
        """Get current positions.

        Returns:
            List of positions
        """
        response = self._request("GET", "portfolio/positions")
        return response.get("positions", [])

    def get_balance(self) -> Dict:
        """Get account balance.

        Returns:
            Balance information
        """
        response = self._request("GET", "portfolio/balance")
        return response["balance"]


# Usage Example
if __name__ == "__main__":
    # Initialize
    api = KalshiAPI(
        email="your-email@example.com",
        password="your-password"
    )

    # Get open markets
    markets = api.get_markets(status="open", limit=10)
    print(f"Found {len(markets)} open markets")

    # Get specific market
    market = api.get_market("INXD-24JAN01-T4200")
    print(f"Market: {market['title']}")

    # Place order (example - be careful!)
    # order = api.create_order(
    #     ticker="INXD-24JAN01-T4200",
    #     side="yes",
    #     quantity=1,
    #     price=50
    # )

    # Check positions
    positions = api.get_positions()
    for pos in positions:
        print(f"{pos['ticker']}: {pos['quantity']} contracts")

    # Check balance
    balance = api.get_balance()
    print(f"Balance: ${balance['amount']/100:.2f}")
```

## Output Format

```markdown
# API Wrapper: {{API Name}}

## Installation

​```bash
pip install requests
​```

## Quick Start

​```python
from api_wrapper import {{ClassName}}

# Initialize
api = {{ClassName}}(api_key="your-key-here")

# Example usage
{{basic example}}
​```

## Complete Code

​```python
{{Full wrapper class with all methods}}
​```

## Available Methods

### `{{method_name}}({{params}})`
{{Description}}

**Parameters**:
- `{{param}}` ({{type}}): {{description}}

**Returns**: {{return type and description}}

**Example**:
​```python
{{usage example}}
​```

## Error Handling

All methods raise `Exception` on API errors with formatted error messages.

​```python
try:
    result = api.some_method()
except Exception as e:
    print(f"API Error: {e}")
​```

## Rate Limits

{{API rate limit info from docs}}

## Authentication

{{Explain how to get API key/credentials}}

## Testing

​```python
# Test script
{{Ready-to-run test code}}
​```

## Documentation Reference

Official docs: {{URL}}
```

## Best Practices

Include in generated code:
- ✅ Type hints for parameters and returns
- ✅ Comprehensive docstrings
- ✅ Error handling with descriptive messages
- ✅ Session reuse for performance
- ✅ Sensible defaults
- ✅ Pagination helpers for list endpoints
- ✅ Example usage in docstrings
- ✅ Logging for debugging (optional)

Avoid:
- ❌ Hardcoded credentials
- ❌ Ignoring HTTP errors
- ❌ Missing required parameters
- ❌ Undocumented methods

Code should be production-ready: copy, add credentials, run. No modifications needed.
