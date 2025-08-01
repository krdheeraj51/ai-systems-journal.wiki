### 🧱 Goal:

We’ll create a chain that takes a user’s topic and returns a short **fun fact** using an LLM.

---

### Step 1: Setup & Install

Make sure you have LangChain and an LLM provider installed. Since you're using Azure OpenAI:

```bash
pip install langchain openai
```

---

### Step 2: Set Up Your API Key (Azure OpenAI)

You’ll need to configure your credentials like this in code:

```python
import os
os.environ["OPENAI_API_TYPE"] = "azure"
os.environ["OPENAI_API_BASE"] = "https://<your-endpoint>.openai.azure.com/"
os.environ["OPENAI_API_KEY"] = "<your-api-key>"
os.environ["OPENAI_API_VERSION"] = "2023-05-15"
```

Replace the placeholders with your actual values.

---

### Step 3: Basic LLMChain Example

```python
from langchain.chat_models import AzureChatOpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

# 1. Set up the LLM
llm = AzureChatOpenAI(
    deployment_name="your-deployment-name", 
    temperature=0.7
)

# 2. Create a prompt template
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Tell me a fun fact about {topic}."
)

# 3. Create the chain
chain = LLMChain(llm=llm, prompt=prompt)

# 4. Run the chain
response = chain.run("octopuses")
print(response)
```
