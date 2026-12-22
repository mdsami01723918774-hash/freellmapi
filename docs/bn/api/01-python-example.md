# OpenAI Python SDK উদাহরণ

[English API reference](../../en/api/01-rest-api.md)

FreeLLMAPI লোকালভাবে চালান। ড্যাশবোর্ডের **Keys** পেজ থেকে unified key নিন। `base_url`-এ লোকাল FreeLLMAPI endpoint ব্যবহার করুন:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:3001/v1", api_key="freellmapi-...")

resp = client.chat.completions.create(
    model="gemini-3.5-flash",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```
