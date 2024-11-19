# LLM Agent 技術研究X實作
Welcome to the agent-study wiki!

我目前開了GPU LLM server，大家可以使用以下範例code 來實作，採用openai 介面，資源只給本團隊，URL勿外傳


```python 
# response version
from openai import OpenAI
url = 'http://202.5.255.36:5003/v1'
client = OpenAI(
    base_url=url,
    api_key='deepstudio'
)

response = client.chat.completions.create(
  model="meta-llama/Llama-3.1-8B-Instruct",
  messages=[
    {"role": "system", "content": "You are a finacial expert."},
    {"role": "user", "content": "我該如何制定我的財務計劃？"}
  ],
  stream=False
)
print(response.choices[0].message.content)
```


```python
# streaming version 
from openai import OpenAI
url = 'http://202.5.255.36:5003/v1'
client = OpenAI(
    base_url=url,
    api_key='deepstudio'
)

stream = client.chat.completions.create(
  model="meta-llama/Llama-3.1-8B-Instruct",
  messages=[
    {"role": "system", "content": "You are a finacial expert."},
    {"role": "user", "content": "我該如何制定我的財務計劃？"}
  ],
  stream=True
)

for chunk in stream:
  print(chunk.choices[0].delta.content, end='')
```



## 論文參考


## 實作項目


## 參考架構
來自openai 的工程師寫的文章[LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)

![agent struct](https://github.com/DeepStudio-TW/agent-study/blob/main/images/agent-overview.png)

## Reference and Study
1. Memory Caching 
* [github: mem0](https://github.com/mem0ai/mem0)
* [github: GPTCache](https://github.com/zilliztech/GPTCache)
* [LangChain Caching](https://python.langchain.com/v0.1/docs/modules/model_io/llms/llm_caching/)
* [what is Memory?](https://langchain-ai.github.io/langgraph/concepts/memory/)
        - repo: https://github.com/langchain-ai/memory-template.git
2. VectorStory 
* [github: faiss](https://github.com/facebookresearch/faiss)
* [Milvus](https://milvus.io)
* [chroma](https://www.evanlin.com/advanced-retrieval-for-ai-with-chroma-note/)
3. LangGraph
* [使用LangGraph 控制流程](https://medium.com/財務金融資料科學/金融科技-如何用llm撰寫高品質的文章-3-使用langgraph打造素材選擇與審稿的流程-6452d4bfacd9)
* [github: human in the loop](https://github.com/langchain-ai/langgraph/tree/main/examples/human_in_the_loop)
* [github: agent executor](https://github.com/langchain-ai/langgraph/tree/main/examples/agent_executor)
* [Plan-and-Execute Agents](https://blog.langchain.dev/planning-agents/)
* https://langchain-ai.github.io/langgraph/tutorials/customer-support/customer-support/
* https://langchain-ai.github.io/langgraph/tutorials/multi_agent/multi-agent-collaboration/
4. Blog
* Arize [Agent Architectures](https://arize.com/blog-course/llm-agent-how-to-set-up/agent-architecture/)
* AWS [What are AI Agents?](https://aws.amazon.com/what-is/ai-agents/?nc1=h_ls)
* Aparna Dhinakaran [Choosing Between LLM Agent Frameworks](https://towardsdatascience.com/choosing-between-llm-agent-frameworks-69019493b259)
5. Course
*  Berkeley RDI [CS294/194-196 Large Language Model Agents](https://rdi.berkeley.edu/llm-agents/f24)
   * [LLM Agents MOOC](https://www.youtube.com/playlist?list=PLS01nW3RtgopsNLeM936V4TNSsvvVglLc)
* [LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) teaching courses provided by LangChain
6. YouTube
* [LLM Agents](https://www.youtube.com/playlist?list=PLF9MB5-iSvcup5TC1lG8AS7snmgMpP9Lc)
7. Github Awesome LLM Agent
* [Awesome LLM-Powered Agent](https://github.com/hyp1231/awesome-llm-powered-agent?tab=readme-ov-file)
* AGI-Edgerunners [LLM-Agents-Papers](https://github.com/AGI-Edgerunners/LLM-Agents-Papers)
* Zjunlp [LLM Agents Papers](https://github.com/zjunlp/LLMAgentPapers)