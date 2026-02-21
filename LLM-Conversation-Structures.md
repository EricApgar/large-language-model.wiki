Most LLMs on HuggingFace (or at least [Phi-4 Multimodal](https://huggingface.co/microsoft/Phi-4-multimodal-instruct) and [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b)) are designed to handle a specific type of formatted input. While you can send raw, bare text to the LLM, they often will do better with some guardrails around your input text.

*For Example*:
User's ask: "Name a primary color."  

### No formatting:
Model Input: ```response = llm.generate('Name a primary color.')```  

### Formatting:
User's ask: "Name a primary color."  
Model Input: ```response = llm.generate('Name a primary color.')```  

---

## How do I manager conversations and where do they sit?
OpenAI has a conversation builder with a separate library ```openai-harmony```. Microsoft can apply a chat template, but only after you load an LLM tokenizer.

The idea of a conversation, a back and forth between two entities, is divorced from anything LLM related. So a core conversation object should be separately tracked and managed from LLMs. I should be able to create a conversation structure and instance regardless of whether I use an LLM.

On the flip side, when you want to use an LLM, there are things that you have to do to a conversation object to prepare it for LLM ingestion. And these things change depending on the LLM in question. They also may require additional libraries that depend on the LLM in question. So it makes sense that there should be some independent ```Conversation()``` class, but also each model should have some way to ingest a conversation and turn it into the proper format needed to generate a response.
