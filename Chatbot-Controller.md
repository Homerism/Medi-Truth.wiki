## Chatbot Controller

### Start_conversation()
This function uses an open ai api in order to initiate a chatbot conversation. Once communication is established with the api, the function outputs a hello message for the user to read and respond to. 

### Get_ai_response()
This function takes in two parameters, one for the conversation history and one for the user’s input. Both parameters are sent to the api so that the chatbot can answer the user’s current question, in addition to knowing the previous questions answered already. This is done in the event that the user asks the same question more than once.
