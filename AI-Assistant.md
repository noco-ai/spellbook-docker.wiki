Requirements: ExLlama is required for routing to work. For a real-time experience, a 30X0 or better is needed.

The AI assistant application leverages large language models like Llama to engage in dynamic and contextually rich conversations. Users can ask questions, seek information, or request the model to perform text-based tasks such as writing, editing, or brainstorming ideas. The model can comprehend the input query and generate responses in natural language, making the interaction smooth and user-friendly. In addition to accessing LLMs, the primary advantage of using Spell Book over a vanilla LLM chat client is its function calling and model routing abilities. To take advantage of these, two models are required to be running: **Llama 7B (ExLlama)** and **T5 Large v2**. These two models are used in conjunction with two Loras to provide the function calling services for Spell Book. To start these models, go to the [Servers](/#/servers) tab and follow these directions.

**Step #1: Download Models**  
Models can be downloaded via the UI on each backend server that is running. Start by navigating to Servers > golem-xxxxxx > Available Skills > Embedding. You will need to download both T5 Large v2 and Llama 7B (ExLlama) for routing to work; they are highlighted by the UI to make them easier to find. T5 is found under embeddings, and Llama 7B is found under Language Models. Download any other models you are interested in using; if you do not see the model you want to use, it can be added with the Custom Skill button.  
![install-1](https://github.com/noco-ai/spellbook-docker/assets/150073152/58dd7183-ec61-420f-ac47-4f9fe22920bb)


**Step #2: Run Models**  
Once the models have finished downloading, they will appear in the Servers > golem-xxxxxx > Installed Skills area. They can be run by clicking on the icon on the far right that looks like a computer screen.  
![install-2](https://github.com/noco-ai/spellbook-docker/assets/150073152/f11d2f35-c9f4-4fde-ab60-b500b6325e29)


### Shortcuts

Shortcuts allow you to access chat abilities and language models when automatic routing is not sending the request to the correct model or chat ability. Shortcuts are emojis that are prepended to a chat request. There are also several pre-defined shortcuts to control the context that is sent to the model. If function and skill pinning are turned on, manual selection also extends the routing definitions, so similar requests will be routed to the chat ability or language model automatically. Below are some examples of how to use shortcuts.

#### Chat Ability Shortcuts

Each chat ability can be accessed with the shortcut emoji that appears at the beginning of its definition. This emoji also appears below the selected skill icon in the chat session.

**Example:** 🌞 What is the current temp in Chicago?  
![install-5](https://github.com/noco-ai/spellbook-docker/assets/150073152/a7ef6b68-bbdd-40dc-8fce-16489a1b83c6)

#### Skill Shortcuts

You can also access language models with a shortcut. The emoji that represents which language model a request can be sent to is found at the beginning of its name in the Online Skills section of the [Servers](/#/servers) configuration. This emoji is also output in the chat session in the left-hand column under the circular icon.

**Example:** ⚡ How do I open port 9000 on a Linux box?  
![install-4](https://github.com/noco-ai/spellbook-docker/assets/150073152/303fa3a7-06ae-4320-ab0a-6dc25e225d89)


#### Context Limit Shortcuts

You can also control the number of past messages that are sent to the language model by using the 👉 and 👆 emojis. This is useful if only a small part of the conversation is relevant to the next chat round and you are trying to save money on API calls to OpenAI. In the two examples below, the first will send only the one message to GPT-4. The second example sends the last 5 user/assistant responses to GPT-3.5.

**Example:** 👉✨ What is wrong with this code block?  
**Example:** 👆5️⃣⚡ Summarize our conversation so far.

#### Chat Ability and Skill Pinning

The Chat Ability and Skill pinning is functionality that allows the user to extend the definitions for routing. When pinning is enabled and a manual route is selected with an emoji, the function calling system will save the definition of the guessed function or knowledge domain to the database. Future similar chat requests will automatically be routed based on these extended definitions, making the function calling features work better with more use and manually selecting routes.  
![install-3](https://github.com/noco-ai/spellbook-docker/assets/150073152/d9b8cc18-94ef-4382-a726-e235abd177be)


### Custom Skills/Models

You can define your own models to be used by the various chat abilities on the [Servers](/#/servers) page. Click on the Add Skill button. The most important fields are explained below. For the most part, you can copy and paste an existing definition and change a few key fields.  
![install-6](https://github.com/noco-ai/spellbook-docker/assets/150073152/ac637ad6-dec8-47ef-9d36-0c949e60cbb5)


**Label** Must be unique.  
**Routing Key** Must be unique.  
**Moe Domain** Definitions for model routing.  
**Moe Function** Definitions for model routing.  
**Model > Name** The last part of the HuggingFace URL for the model repository.
