Incident Management supports basic token authentication for programmatic access to our public APIs.

Embed the username and API key in the URL using the format `username:api_key@domain_name`. For example:

---

curl -k "https://my-username:<my_api_key>@api.moogsoft.ai/v1/integrations/metrics"\

    -H "Content-Type: application/json"

    -d '{ "metric": "your-metric", "data": 10, "source": "www.your-source.com", "key": "dev", "tags": { "key": "value" }, "utc_offset": "GMT-07:00"}'

---