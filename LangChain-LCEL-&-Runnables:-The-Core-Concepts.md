### 1. The "Universal Handle": Runnables
LangChain transformed its library by making every major component (Models, Prompts, Parsers, Retrievers) a **Runnable**.

- **The Goal:** Standardization. Instead of learning different methods like `.predict()` or `.format()`, you now use one standard "trigger."
- **The Method:** `.invoke()` → Every Runnable responds to this method. 📥  
- **Standard Input:** Usually a Python dictionary  
  ```python
  {"key": "value"}
</code></pre><hr><h3>2. The Assembly Line: RunnableSequence (<code inline="">|</code>)</h3><p>The pipe operator <code inline="">|</code> is the heart of LCEL. It creates a sequence where data flows from left to right. 🖇️</p><ul><li><p><strong>Syntax:</strong></p><pre><code class="language-python">chain = prompt | model | parser
</code></pre></li><li><p><strong>How it works:</strong><br>The output of the prompt is automatically fed as the input to the model, and so on.</p></li></ul><hr><h3>3. The Functional Toolbox: Primitives</h3><p>To handle complex data flow, LangChain provides <strong>Primitives</strong>. These act as traffic controllers for your data. 🚦</p>
Primitive | Purpose | Use Case
-- | -- | --
RunnableParallel | Executes multiple paths at once | Fetching "Context" and "Question" simultaneously in RAG 🛣️
RunnablePassthrough | Passes data through unchanged | Keeping the original user question alive for later steps 🚰
RunnableLambda | Wraps a Python function as Runnable | Cleaning text or custom calculations 🛠️
RunnableBranch | Adds if-else logic to the chain | Routing queries (e.g., Refund vs Technical Support) 🌿

<hr><h3>4. Key Takeaways for Revision</h3><ul><li><p><strong>Composition:</strong> You can nest these. A <code inline="">RunnableParallel</code> can sit inside a <code inline="">RunnableSequence</code>.</p></li><li><p><strong>Efficiency:</strong> <code inline="">RunnableParallel</code> runs tasks concurrently, improving performance.</p></li><li><p><strong>Debugging:</strong> Every step is a Runnable → you can call <code inline="">.invoke()</code> at any stage to inspect data 🔍</p></li></ul><hr><h3>5. RunnableSequence (<code inline="">|</code>)</h3><p>This is the standard "chain" that passes output from one step to the next.</p><p><strong>Example:</strong> Generate a joke and convert it to uppercase.</p><ul><li><p><strong>Logic:</strong><br>Topic ➡️ Joke Prompt ➡️ LLM ➡️ Uppercase Lambda</p></li></ul><pre><code class="language-python">chain = prompt | model | RunnableLambda(lambda x: x.content.upper())
</code></pre><hr><h3>6. RunnableParallel</h3><p>Run multiple operations simultaneously and return results as a dictionary. 🛣️</p><p><strong>Example:</strong> Get both summary and genre of a movie.</p><pre><code class="language-python">analysis_chain = RunnableParallel(
    summary=summary_prompt | model,
    genre=genre_prompt | model
)

# Output:
# {"summary": "...", "genre": "..."}
</code></pre><hr><h3>7. RunnablePassthrough</h3><p>Passes input unchanged. Useful when you need to retain original data. 🚰</p><p><strong>Example:</strong> Keep both retrieved context and original question in RAG.</p><pre><code class="language-python">setup_and_retrieval = RunnableParallel(
    context=retriever,
    question=RunnablePassthrough()
)
</code></pre><hr><h3>8. RunnableLambda</h3><p>Wrap any Python function as a Runnable. 🛠️</p><p><strong>Example:</strong> Count words in model output.</p><pre><code class="language-python">def count_words(text):
    return len(text.split())

count_runnable = RunnableLambda(count_words)

full_chain = prompt | model | str_parser | count_runnable
</code></pre><hr><h3>9. RunnableBranch</h3><p>Implements conditional logic (if-else routing). 🌿</p><p><strong>Example:</strong> Route input based on type.</p><pre><code class="language-python">route_chain = RunnableBranch(
    (lambda x: "❓" in x["input"], question_chain),
    (lambda x: "!" in x["input"], exclamation_chain),
    general_chain  # Default path
)
</code></pre><pre><code>
---