

!! consider dialogue history sequence, weight chat history

!! note: chat history will include user question, agent response, tool calling result

1. dialogue history agent needs rag search user chat history, the agent will input user_name:str, return chat history in json_format:str. (dialogue history agent will summarise chat history and label user, pass label and chat history to next agent)

For dialogue history agent: the agent aims to get user preference at first.

2. recommend agent will input user_query:str, user_labels: List[str] (user label could have one or many), top_k:int (no need to fix top_k for now), rag search user meta data and user review.

For recommend agent: the agent aims to get user meta data and based on the data give recommendations.

3. reason agent needs rag search user chat history, the agent will not input anything, the rag search function only for this round, user question + dialogue history agent + recommend agent.

For reason agent: the agent aims to get user chat history for the previous dialogue history agent and recommend agent, then explain the reason of label (from dialogue history) and recommendations (from recommend agent).

We need three independed functions.


