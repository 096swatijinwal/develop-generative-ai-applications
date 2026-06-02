# PromptTemplate in LangChain

## Introduction

While working with Large Language Models (LLMs), writing prompts manually again and again becomes repetitive and difficult to manage.

Example:

```txt id="u2y7qa"
Explain Python in simple words
Explain Java in simple words
Explain AI in simple words
```

Only one word changes, but the entire prompt is rewritten every time.

To solve this problem, LangChain provides `PromptTemplate`.

---

# What is PromptTemplate?

`PromptTemplate` helps create reusable prompts with dynamic placeholders.

Instead of hardcoding complete prompts repeatedly, we define:

* a prompt structure
* variable placeholders

The values are inserted dynamically later.

---

# How PromptTemplate Works

Workflow:

```txt id="m7p4dx"
Template
   +
Variables
   ↓
Final Prompt
```

Example:

Template:

```txt id="f8r2nv"
Explain {topic} in simple words
```

Variable:

```txt id="e5q1la"
topic = "LangChain"
```

Final Prompt:

```txt id="j3w9pk"
Explain LangChain in simple words
```

---

# Import Required Libraries

```python id="z6v8qm"
# Import PromptTemplate
from langchain_core.prompts import PromptTemplate
```

---

# Creating a Basic PromptTemplate

```python id="t1m4xr"
# Create prompt template
prompt_template = PromptTemplate.from_template(
    "Explain {topic} in simple words"
)
```

---

# Understanding Placeholders

`{topic}` is called a placeholder or input variable.

The actual value will be inserted later using `.format()`.

---

# Formatting the Prompt

```python id="u8k2pv"
# Insert value into placeholder
final_prompt = prompt_template.format(
    topic="LangChain"
)

print(final_prompt)
```

---

# Output

```txt id="v4n7ca"
Explain LangChain in simple words
```

---

# Using Multiple Variables

PromptTemplate can also handle multiple placeholders.

---

# Example

```python id="y9r1dk"
# Create template with multiple variables
prompt_template = PromptTemplate.from_template(
    "Explain {topic} to a {audience}"
)

# Format prompt
final_prompt = prompt_template.format(
    topic="Artificial Intelligence",
    audience="beginner student"
)

print(final_prompt)
```

---

# Output

```txt id="n5m8ql"
Explain Artificial Intelligence to a beginner student
```

---

# Why PromptTemplate is Useful

Benefits:

* reusable prompts
* cleaner code
* dynamic input handling
* easier maintenance
* scalable applications

Without PromptTemplate:

* prompts become repetitive
* code becomes messy

With PromptTemplate:

* prompts become modular and reusable

---

# PromptTemplate with LLM

Now we can send the formatted prompt to the model.

---

# Example Workflow

```txt id="d8q4wf"
PromptTemplate
      ↓
Formatted Prompt
      ↓
LLM
      ↓
Response
```

---

# Example

```python id="p7v3mx"
# Import Gemini model
from langchain_google_genai import GoogleGenerativeAI

# Create model
llm = GoogleGenerativeAI(
    model="gemini-2.5-flash"
)

# Create template
prompt_template = PromptTemplate.from_template(
    "Explain {topic} in simple words"
)

# Format prompt
final_prompt = prompt_template.format(
    topic="Neural Networks"
)

# Generate response
response = llm.invoke(final_prompt)

print(response)
```

---

# Summary

In this notebook, we learned:

* what PromptTemplate is
* why PromptTemplate is useful
* how placeholders work
* how to dynamically insert values
* how PromptTemplate connects with LLMs

PromptTemplate is one of the foundational building blocks in LangChain and is widely used in AI applications for creating reusable and dynamic prom