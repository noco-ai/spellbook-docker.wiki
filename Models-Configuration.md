# Online Skills

Skills is another name of AI models running using the Python backend Elemental Golem. These skills are mostly local models but can also be wrappers for accessing APIs in OpenAI. The online skills list displays all the models that are running across all the backend servers. It allows any administrator account to stop a skill or change its configuration settings.

![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/e55bbaff-90b6-45c8-9342-6bacfb469c0e)
- **#1 Configure Skill** Change configuration data like API keys and other default settings
- **#2 Stop Skill** Stop a running skill
- **#3 Skills List** List of all the running skills/models, shows estimated ram, server, status. etc
- **#4 Refresh** Refresh the list of running skills

# Server and Model Management

Each server will display back information like RAM, GPU RAM, HD and other stats that are useful for deciding where to download and run a model. The information about the server can be refreshed with the button in the upper right-hand corner. 
![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/0766a436-9da7-4e73-a3f8-940ff23350b6)

# Running a Model

Under each server there is a list of **Installed Skills**. You can run as many copies of the model as your system ram will hold and they will all be used for tasks.

![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/b04fd8f2-0dc8-40a3-9516-f452ca10c3f5)
- **#1 Run Skill** Opens the dialog box to select what device to run the model on
- **#2 Device Options** Select what device to run the skill on
- **#3 Run model** Run the model/skill

# Downloading a Model

![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/99e695c3-367e-49b0-9a0c-4f8ae1e88497)
- **#1 Download Skill** Downloads the model from Hugging Face, Civit.ai or GIT repository
- **#2 Custom Skill** Opens dialog box to define a custom skill

# Defining a Custom Model

Click on the Add Skill button. For the most part, you can copy and paste an existing definition and change a few key fields to point to your model on HuggingFace.

![image](https://github.com/noco-ai/spellbook-docker/assets/150073152/24460a76-fcb0-4288-881a-4ae24902ce43)

![install-6](https://github.com/noco-ai/spellbook-docker/assets/150073152/ac637ad6-dec8-47ef-9d36-0c949e60cbb5)

**Label** Must be unique.  
**Routing Key** Must be unique.  
**Moe Domain** Definitions for model routing.  
**Moe Function** Definitions for model routing.  
**Model > Name** The last part of the Hugging Face URL for the model repository. For example TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF for HF URL https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF