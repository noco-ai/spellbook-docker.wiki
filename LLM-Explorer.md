# Chat Sandbox
The Chat UI in LLM explorer offers an experience similar to the OpenAI chat sandbox for writing zero and multi-shot prompts for use in agents.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/ad23789b-9dee-4c59-8df8-8ead0690a712)

## Generation Settings / System Message
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/b36a9b12-88c7-44f8-87ce-32d339624b5b)

- **System Message:** Defines the system message to send to the LLM model(s). This is formatted and prepended to the input/output examples.
- **Top K:** Adjust the top K parameter (default is 50).
- **Top P:** Adjust the top P parameter (default is 0.9).
- **Min P:** Adjust the minimum P parameter (default is 0.05).
- **Temperature:** Adjust the temperature setting (default is 1).
- **Mirostat:** Turn the mirostat setting on or off (default is off).
- **Seed:** Set the seed for generation. Default is -1 (random).

## Features
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/07917ae1-2492-4e5e-bfbf-c52bf0488204)

- **#1 Add/Remove input examples** The plus and minus button in the lower left-hand corner allow for the addition and removal of input/output example pairs to feed into the model(s).

- **#2 Max completion tokens** Max number of completion tokens

- **#3 Number of Generations** Number of generations per model

- **#4 Model(s) Selector** Multi-select list of models to test

- **#5 Copy to Clipboard** Copies the output to the clipboard.

- **#6 Model name** The name of the model producing the completion tokens.

- **#7 Token stats** Stats on how long each token took and other totals.
### Exclude Example / Copy to Input
When this checkbox is selected the input/output example is not sent to the model. This combined with the Copy to Output allows for saving validation examples for testing new models.

### Token per Second and Count Totals
Each model that creates a generation will output how fast it did so and it's input and completion token count.