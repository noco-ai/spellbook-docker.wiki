# Chat Abilities
Chat abilities are functions that can be activated while interactive with the AI assistant if they are enabled and configured. The currently implemented abilities interact with loaded AI models and external APIs to bring real time information into the assistant experience.

## Bing News
Uses Bing News API to search for current news stories, will attempt to read and summarize the news articles.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/2f364ec9-25c8-43e5-bfb2-3d9acbe89a5d)

## Current Weather
Uses Accuweater API to get the current conditions for a location by name
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/3b1f4a58-4cf8-4329-84df-3202482495a2)

## Dynamic Functions
The dynamic function ability allows you to create simple TypeScript functions using GPT-4 that are then stored and accessed when you ask similar questions, the OOB database includes 35+ generated function to solve common math problems, something small LLMs are terrible at. To use the skill just append the 🧪 the question and GPT-4 will try to generate a function to solve the problem instead of the language model handling it.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/795db034-ff8b-4844-b2a5-eb24f4c89d59)

## FTP Transfer
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/8539eb1d-4a39-4bb5-991f-ff16715622b5)
This chat ability can upload files from the workspace to a sever using the FTP protocol.

## Image Analyzer
The image analyzer ability lets you run classification and object detection on images in the chat session. If no file name is given the ability will use the last image in the chat session.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/fa032ecb-b3a7-4de9-9112-f2aee590417e)

## Image Generator
This ability allows users to generate images based on prompts. The quality and accuracy of the generated images are dependent on the provided negative prompt and settings such as steps, guidance scale, height, and width.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/3c7c87ef-102a-449c-b8f0-326eca704b73)

## Language Translator
The translator ability uses the Alma models to preform translation from one language to another. Specify the text you want to translate and the language you want to transfer it to, the model can correctly guess the input language reliably.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/e3bf9851-1607-41c8-9c1d-ead0b30dfc39)

## Music Generator
This ability uses the MusicGen models from Meta to create music clips up to 30 seconds based off a text prompt.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/ad2a1318-fa65-4afd-b740-7897fc38f346)

## Telenyx SMS
The Telenyx SMS and MMS ability allows you to send outgoing SMS and MMS messages using the Telenyx API. This ability requires you have a Telenyx API key and outgoing phone number configured.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/350f324d-bb76-4048-90fb-767c400b047c)

## Text to Speech
The text to speech ability can take a text string as input and output a wav file with a human voice of the input text.
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/dfe7becf-7f11-4dd0-bdca-3c3536176299)
