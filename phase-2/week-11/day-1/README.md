Home Assignment 1:
LangChain Model Switching

Objective: Integrate LangChain into the User Story-to-Test Case Generator application developed during Week 3 and implement the model-switching functionality.

Requirements:

1. Integrate LangChain into the existing application.
2. Implement the model-switching component using LangChain.
3. Support switching between different LLM providers or models based on configured requirements.
4. Handle scenarios such as API rate limits (HTTP 429 errors), model availability issues, and task-specific model selection.
5. Test the implementation to verify that model switching works as expected.

Expected Outcome: An enhanced User Story-to-Test Case Generator application that uses LangChain to support configurable model switching and appropriate fallback behavior.

---

Home Assignment 2:
LangChain Persistent Memory with MongoDB

Objective: Integrate LangChain's memory functionality with the existing RAG-based Test Case Generator application to store and retrieve conversation history using MongoDB.

Requirements:

1. LangChain Integration: Integrate LangChain into the existing RAG Test Case Generator application.
2. MongoDB Collection: Create a separate MongoDB collection to store memory and test case generation history.
3. Persistent Memory: Implement memory functionality using LangChain and MongoDB to maintain conversation context across sessions.
4. Unique Identifiers: Generate unique conversation IDs, execution IDs (where applicable), and memory record IDs to track each test case generation.
5. Generation Metadata: Store the user's query, generated test cases, conversation and execution details, and the generation date and time in MongoDB.

Expected Outcome: An enhanced RAG Test Case Generator application that maintains persistent conversation memory and stores test case generation history in a dedicated MongoDB collection.
