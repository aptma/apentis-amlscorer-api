# APENTIS API

The **APENTIS API** enables external systems — such as CRMs, onboarding tools, or custom platforms — to securely integrate with the Apentis platform.

The API is designed to integrate seamlessly with the Apentis backend, using secure authentication methods.

## Documentation

[Webhook V1 event fields and REST identifiers](docs/webhook-events.md)

The full API documentation is available here:

[👉 View APENTIS API Swagger documentation](https://api.apentis.com/)
[👉 View APENTIS API Gitbook documentation](https://apentis.gitbook.io/apentis-api/)

---

## Technologies
- OpenAPI 3.0 Specification
- Swagger UI (self-hosted)
- GitHub Pages for free hosting

## Testing

Automated tests verify that the `openapi.yaml` specification is valid. Install
the test dependencies from `requirements-dev.txt` and run `pytest`:

```bash
pip install -r requirements-dev.txt
pytest
```

---

## License
This project is intended for Apentis internal and partner use only.
Unauthorized distribution or replication is prohibited.

