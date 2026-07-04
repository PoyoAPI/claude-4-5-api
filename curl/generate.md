# Claude 4.5 cURL Examples

Use this request to call claude-sonnet-4-5-20250929 with the Anthropic-style Messages endpoint.

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/v1/messages" \
  --header "x-api-key: $POYO_API_KEY" \
  --header "content-type: application/json" \
  --data '{
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 700,
  "system": "You are a concise senior engineering assistant.",
  "messages": [
    {
      "role": "user",
      "content": "Create a concise launch-readiness checklist for an AI API integration that will be used by a product team."
    }
  ]
}'
```

To switch model variants, change `model` to `claude-opus-4-5-20251101` or `claude-haiku-4-5-20251001`.

## Expected Response Shape

```json
{
  "id": "msg-example",
  "type": "message",
  "role": "assistant",
  "model": "claude-sonnet-4-5-20250929",
  "content": [
    { "type": "text", "text": "..." }
  ],
  "usage": {
    "input_tokens": 123,
    "output_tokens": 456
  }
}
```
