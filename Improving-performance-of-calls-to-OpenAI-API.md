The turnaround time between sending the board state to the AI backend and receiving the updated moves isslower than expected. 

The plan is to initially investigate payload size, including full board state and map metadata, to increasing serialization and network transmission time. 

We will add detailed instrumentation on both the frontend and backend to measure each stage of the request lifecycle, including payload creation, network latency, OpenAI processing time, and response parsing.