# Serverless inventory API on AWS

A small Python service lets a client save an inventory item and look it up by ID. I used **AWS SAM** to define the HTTP routes, Lambda function, permissions and DynamoDB table together. A browser-based tester sends requests and displays the response status and JSON.

[Lambda handler](src/handler.py) · [Infrastructure template](template.yaml) · [Browser tester](local_tester.html) · [Sample requests](events)

## Follow an item through the API

| Request | What happens | Response |
|---|---|---|
| `POST /items` | Lambda checks the ID and writes the JSON document to DynamoDB. | `201` with the ID, or `400` for a missing ID |
| `GET /items/item-001` | Lambda looks up the item by its string partition key. | `200` with the saved document, or `404` if absent |

API Gateway routes both requests to [one Python handler](src/handler.py). DynamoDB needs decimal values for fractional numbers. The handler converts nested floats to `Decimal` on write and back to JSON-compatible numbers on read.

**Demo scope.** Writing an existing ID replaces the stored item. The template allows cross-origin requests and defines no authentication. Use sample data only. A deployment creates billable AWS resources.

## Try a request

With the [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html), AWS credentials and Python 3.12 installed, run these commands from the repository root.

```bash
sam build
sam deploy --guided
```

Choose a stack name such as `week3-serverless-api` and a region. Review the proposed resources and IAM changes. Once deployed, copy the **ApiUrl** stack output into [local_tester.html](local_tester.html) opened from your local checkout, or set it in the terminal below without a trailing slash.

```bash
API_URL="https://YOUR-API-ID.execute-api.YOUR-REGION.amazonaws.com"
curl -i -X POST "$API_URL/items" \
  -H "Content-Type: application/json" \
  -d '{"id":"item-001","name":"Laptop","price":999.99}'
curl -i "$API_URL/items/item-001"
```

The GET response should include the three values you sent.

```json
{"id":"item-001","name":"Laptop","price":999.99}
```

## Local testing and cleanup

- **Inspect the inputs.** The [POST](events/post-event.json) and [GET](events/get-event.json) fixtures show the API Gateway event format.
- **Test Lambda locally.** With Docker running, `sam local start-api` serves the routes at `http://localhost:3000`. Configure `TABLE_NAME` for a test table and supply AWS credentials with permission to access it. The local API still calls DynamoDB.
- **Inspect logs.** For the example stack, use `sam logs -n ApiFunction --stack-name week3-serverless-api --tail`. Check the table name, AWS region and IAM permissions if a request fails.
- **Remove the demo.** When finished, `sam delete --stack-name week3-serverless-api` removes that stack and its table. Review the stack name and preserve any needed records first.
