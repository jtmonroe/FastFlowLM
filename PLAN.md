# Adding LLGuidance for Structured Output

1. Rewrite the API in [RestHandler.cpp](./src/server/rest_handler.cpp) and
[RestHandler.hpp](./src/server/rest_handler.hpp) to include the parameters for `json_schema`.

[API Docs](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)

1. Rewrite [automodel.hpp](./src/include/AutoModel/automodel.hpp),
[modeling_gemma4e.hpp](./src/include/AutoModel/modeling_gemma4e.hpp), and
[automodel.cpp](./src/common/AutoModel/automodel.cpp) to consume the arguments

2. Document the llguidance api for structured output

3. Implement the structured output in [automodel.cpp](./src/common/AutoModel/automodel.cpp)

4. ...

5. Profit

6. Before Merge, ensure that all TODOS with the pattern `TODO: JTM` are removed
