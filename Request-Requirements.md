> [!NOTE]
> For a thorough explanation of how to use the API documentation, see [Get started with APIs](https://docs.moogsoft.com/moogsoft-cloud/en/get-started-with-apis.html).
Each API request must include the following:
* The URL path and endpoint — for example:
  * `https://api.moogsoft.ai/v1/integrations/metrics`
  * `https://api.moogsoft.ai/v1/integrations/events`
  * `https://api.moogsoft.ai/v1/alerts`
  * `https://api.moogsoft.ai/v1/collectors/datums`
* A content-type header such as: "`Content-type": application/json` **Note**: Most endpoints expect `application/json` as the content type, but there are exceptions. Verify the required content type in the documentation before you send a command.
The API key. To generate an API key, navigate in the Incident Management UI to **Settings** > **Manage API Keys**.
> [!NOTE]
> Users do not have API keys by default. You must create them manually. Read ​​[Manage API Keys](https://api.docs.moogsoft.com/docs/latest/branches/main/docs/Introduction/Manage-API-keys.md) for important notes and details.

Use the following format to submit cURL API requests:

---
curl "https://api.dev.moogsoft.cloud/v1/integrations/events" \`
 `-H "Content-Type: application/json" \`
 `-H 'apiKey: <your-API-key>' \`
 `-d '{`
    `"description": "CPU spike to 75%",`
    `"severity": 4,`
    `"source": "www.your-source.com",`
    `"check": "cpu",`
    `"service": [`
        `"retail",`
        `"support"`
    `],`
    `"tags": {`
        `"key": "value"`
    `}`
`}'
---

While cURL is the most popular, other languages are supported. Use the language selector to view the other supported languages and to use in the request:

<img width="477" height="741" alt="image" src="https://github.com/user-attachments/assets/2b124fbc-9ae0-4327-83ed-1b225d879232" />





