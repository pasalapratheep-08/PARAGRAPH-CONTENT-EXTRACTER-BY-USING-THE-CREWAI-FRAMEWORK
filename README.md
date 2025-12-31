# PARAGRAPH-CONTENT-EXTRACTER-BY-USING-THE-CREWAI-FRAMEWORK

## Project Overview
This project leverages the **CrewAI** framework to create an autonomous multi-agent system designed to analyze raw text and transform it into professional social media content. It demonstrates a **sequential workflow** where one agent performs information extraction and a second agent handles creative writing.

## Features
* **Automated Analysis**: Extracts the most critical points from any provided text.
* **Professional Repurposing**: Converts technical or complex insights into engagement-ready LinkedIn posts.
* **Agentic Collaboration**: Uses a sequential process to ensure data flows logically from the Analyst to the Writer.

## Architecture

### AI Agents
1.  **Content Analyst (Researcher)**:
    * **Role**: Distills complex information into actionable insights.
    * **Goal**: Identify the 3 main takeaways from the input text.
2.  **Professional Writer**:
    * **Role**: Social media expert.
    * **Goal**: Take extracted points and write an engaging 2-paragraph LinkedIn post with hashtags.

### The Process
The crew operates using a `Process.sequential` workflow:
1.  **Task 1**: The Analyst identifies the core themes (e.g., AI automation, creative problem-solving, and job creation).
2.  **Task 2**: The Writer receives the analysis and formats it for a professional audience.

## Prerequisites
* Python 3.10+
* OpenAI API Key
* Required Libraries:
    ```bash
    pip install crewai
    ```

## Setup & Usage
1.  **Environment**: Set your API key in the environment variables:
    ```python
    os.environ["OPENAI_API_KEY"] = "your_key_here"
    ```
2.  **Input**: Define your source text in the `my_paragraph` variable.
3.  **Execution**: Run the `crew.kickoff()` method to start the agents.
4.  **Output**: The final result will be printed as a formatted LinkedIn post.

## Example Output
The system transforms a paragraph about AI in the workplace into a structured post featuring:
* A hook regarding workplace revolution.
* Strategic insights on human-machine collaboration.
* Relevant industry hashtags like `#FutureOfWork` and `#Innovation`.
