### 🎯 Goal for This Step:

Make a simple **conversational chain** using memory, so the system remembers what the user said in earlier messages.

---

### 🔧 Step-by-Step: Add Memory to an LLMChain

Let’s say you want your AI to answer questions, and remember what was asked before.

#### 🔹 Step 1: Import the memory class

```python
from langchain.memory import ConversationBufferMemory
```

#### 🔹 Step 2: Create the memory object

```python
memory = ConversationBufferMemory()
```

#### 🔹 Step 3: Modify your `LLMChain` to include memory

```python
from langchain.chains import ConversationChain

conversation = ConversationChain(
    llm=llm,
    memory=memory,
    verbose=True  # optional: prints intermediate steps
)
```

#### 🔹 Step 4: Talk to it multiple times

```python
print(conversation.predict(input="Hi, my name is Ravi."))
print(conversation.predict(input="What did I just tell you my name was?"))
print(conversation.predict(input="What do you think I like to do for fun?"))
```


