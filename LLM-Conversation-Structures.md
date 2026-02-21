Most LLMs on HuggingFace (or at least [Phi-4 Multimodal](https://huggingface.co/microsoft/Phi-4-multimodal-instruct) and [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b)) are designed to handle a specific type of formatted input. While you can send raw, bare text to the LLM, they often will do better with some guardrails around your input text.

*For Example*:
User's ask: "Name a primary color."  

### No formatting:
Model Input: ```response = llm.generate('Name a primary color.')```  

### Formatting:
User's ask: "Name a primary color."  
Model Input: ```response = llm.generate('Name a primary color.')```  
