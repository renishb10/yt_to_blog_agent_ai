# ✍️ Blog Generation Crew with CrewAI

This project demonstrates how to build a simple **multi-agent system** using [CrewAI](https://github.com/joaomdmoura/crewai).  
It sets up two collaborating AI agents — a **blog researcher** and a **blog writer** — to automatically generate blog posts on a given topic.

---

## 🚀 How It Works

1. **Agents**

   - `blog_researcher`: Gathers information on the topic.
   - `blog_writer`: Uses the research to draft a blog post.

2. **Tasks**

   - `research_task`: Researches the given blog topic.
   - `write_task`: Writes the blog using research findings.

3. **Crew**
   - Both agents are grouped into a `Crew` with sequential execution.
   - Memory and caching are enabled for efficiency.
   - The crew is kicked off with an input topic.

---

## 📂 Code Overview

```python
from crewai import Crew, Process
from agents import blog_researcher, blog_writer
from tasks import research_task, write_task

# Form the crew
crew = Crew(
  agents=[blog_researcher, blog_writer],
  tasks=[research_task, write_task],
  process=Process.sequential,  # Tasks run in sequence
  memory=True,
  cache=True,
  max_rpm=100,
  share_crew=True
)

# Run the crew with a blog topic
result = crew.kickoff(inputs={'topic': 'Introducing Multimodal Llama 3.2'})
print(result)
```
