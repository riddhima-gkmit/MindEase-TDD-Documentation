---
hide:
  - toc
---
# TDD - Test Driven Development

## Tools for TDD

- **pytest**: Primary test runner for this codebase.
- **pytest-django**: Django integration for pytest (sets up the test DB + Django environment).
- **factory-boy**: Generates realistic model instances from factories in `tests/factories/`.
- **pytest-cov**: Produces coverage reports (HTML in `htmlcov/`).
- **Mocks and stubs**: Used mainly to prevent external network calls (e.g., Razorpay) from running during tests.

## Project Test Structure

- `tests/conftest.py`: shared fixtures (including authenticated DRF clients).
- `tests/factories/`: factory classes for model creation (e.g., `UserFactory`, `TenantFactory`, `PaymentTransactionFactory`).
- `tests/tenant/`: tenant models/serializers/views tests.
- `tests/payment/`: payment models/serializers/views tests.

## Example Test Case

This is a minimal example using an actual factory from this project:

```python
import pytest
from tests.factories.tenant_factory import TenantFactory

@pytest.mark.django_db
def test_tenant_is_active_by_default():
    tenant = TenantFactory()
    assert tenant.is_active is True
```

## Executing Test Cases

```bash
# Run all tests
uv run pytest

# Run a specific area
uv run pytest tests/tenant/
uv run pytest tests/payment/

# Run tests matching a keyword
uv run pytest -k "payment"
```

## Coverage & Quality

### Terminal commands

```bash
# Run tests with coverage enabled
uv run pytest --cov=.

# Generate detailed HTML report
uv run pytest --cov=. --cov-report=html
```

### HTML Report

<iframe
  src="../htmlcov/index.html"
  width="100%"
  height="700"
  style="border: 1px solid #e1e4e8; border-radius: 6px;"
  title="Coverage Report">
</iframe>