<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Blog Writing Crew with CrewAI

**Project Link:** [View Project](http://nextwork.ai/projects/ai-crewai-blog-writing-crew)

**Author:** Trung Nguyen  
**Email:** khactrung070917@gmail.com

---

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_h6t9b3y7)

---

## Introducing Today's Project!

In this project, I'm going to write a blog post page using CrewAI to do the researcher, writing and editing for me. I'm interested in learning to make more complex workflows through AI for improve efficiency in my work, and also because I like researching and stayig up to date on things I care about.

### Key tools and concepts

The key tools I used include SerperDev tools to do web search via serper API and ScrapWebTool to fetch content from the sources. Key concepts I learnt to use the Crew AI framework, includes how AI agents works, how they collab and how the sequential workflows is like. 

### Challenges and wins

This project took me approximately 1 day to complete. The most challenging part was coming up with the goal, idea and expected output I want each agents to achieve.

### Personal reflection

I did this project today to learn how to use crewAI and to see what a sequential workflow is like. Another skill I want to learn is Dynamic orchestration, so instead of AI doing things fixed order, the agents can be more flexible, like the editor can reject a draft from the writer and the writer will rewrite it.

---

## Installing Python and CrewAI

In this step, I am downloading both python latest version, crewAI CLI, and using Gemini API keys because our CrewAI project needs a powerful AI that can process information in a precise and correct manner.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_v8bn4x1w)

### Understanding the uv package manager

uv is a general Python package manager — this project uses it to create the virtualenv and install CrewAI and its dependencies into it.

---

## Scaffolding the CrewAI Project

In this step, I am to create a new crewAI project with the CLI, familarize myself with the structure of the project. I will then add the API keys for the model that I'm using inside of the enviromentable variables.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_v4nt8wf6)

### Key project files

Three key files are editor, personaname_personatitle, and topic_researcher.jsonc which is used for to configure what my will ai do, their roles, their title, personalities and background. I am essentially creating a crew from people with different profession to write a blog page for me.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_w2dc5nq8)

---

## Configuring AI Agents

In this step, I'm going to use custom agents and fit them to roles I think suit them the most. I'll design goal, and backstory that they will base on to perform their task.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_j3x8n1v6)

### How agent configuration shapes AI behavior

I configured three agents to have different role, goals and backstory so we can identified each agentgs individually. The role defines who the agent is, the Goal is what they want to achieve, backstory provides agent on how they gives their judgement. The {topic} variable is used because we don't want to have a hard coded topic.

---

## Defining the Task Pipeline

In this step, I'm defining the task and expected output for each agent to do. These tasks and output are important because it tells the agent what I want them to do, and how I am expecting the final output to look like.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_p3n8v5w1)

### How the tasks chain together

The tasks chain together by the order they run in, the researcher will be the one getting information, the writer use the information to write out a report/blog, the editor will overlook once again to ensure that everything is correct. Only the editing task has output_file because the last step inside the process.

---

## Connecting YAML Configuration to Python

I'm connecting the agents together using the crew.jsonc file. They will each perform their own task and then work together to product a blog post.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_p3n8v2q6)

### Why method names must match YAML keys

The method names need to match because the CrewAI look up the YAML's agent and context through names, if the name doesn't match, the agent won't be called, it will then lead an errors, KeyErrors.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_h8f4d6a2)

---

## Running the Blog Writing Crew

In this step, I'm going to install Gemini into my project so it can work on the blog post.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_p4n8v1q6)

### How the agents collaborated

I ran my crew and the agents collaborated by letting each other run their respective task, the agent running after will take the work from the agents before and do their job as described.

![Image](http://nextwork.ai/nostalgic_red_daring_kaffir_lime/uploads/ai-crewai-blog-writing-crew_h6t9b3y7)

---

## Adding a Social Media Manager Agent

### Extending the crew with new agents and tasks

### Social media output

### Experimenting with agent backstories

---

---
