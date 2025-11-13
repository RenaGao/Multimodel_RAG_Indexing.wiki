Implementation:

  - Ensure each user has their own vector database, ensure vector database is a new one each time we run agent workflow.
     - Avoid save data into same vector database again and again during testing.
  - Ensure dialogue history and reason, rag search can get all chat history.
  - rag search output format: try dict or dict format str, return raw data to agent.
  - Image rag search, make caption plugin for rag search result.