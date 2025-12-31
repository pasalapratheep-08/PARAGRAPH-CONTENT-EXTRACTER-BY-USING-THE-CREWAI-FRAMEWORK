# PARAGRAPH-CONTENT-EXTRACTER-BY-USING-THE-CREWAI-FRAMEWORK

## 📖 Project Overview
This project leverages the **CrewAI** framework to create an autonomous multi-agent system designed to analyze raw text and transform it into professional social media content. It demonstrates a **sequential workflow** (`Process.sequential`) where one agent performs information extraction and a second agent handles creative writing.

## ✨ Features
* **🔍 Automated Analysis**: Extracts the most critical points from any provided text.
* **✍️ Professional Repurposing**: Converts technical or complex insights into engagement-ready LinkedIn posts.
* **🤝 Agentic Collaboration**: Uses a structured process to ensure data flows logically from the Analyst to the Writer.

## 🏗️ Architecture

### 🤖 AI Agents
1.  **🧠 Content Analyst (Researcher)**:
    * **Role**: Content Analyst.
    * **Goal**: Extract the three most important points from the provided text.
    * **Backstory**: An expert at distilling complex information into simple, actionable insights.
2.  **📝 Professional Writer**:
    * **Role**: Professional Writer.
    * **Goal**: Take the extracted points and rewrite them into a professional LinkedIn post.
    * **Backstory**: A social media expert who knows how to make technology news engaging.

### 🔄 The Process
The crew operates using a linear, sequential workflow:
1.  **📋 Task 1 (Analysis)**: The Analyst identifies the 3 main takeaways from the input paragraph.
2.  **📧 Task 2 (Writing)**: The Writer receives the analysis and formats a 2-paragraph LinkedIn post with hashtags.

## 🛠️ Prerequisites
* **🐍 Python**: Version 3.10+ (Current environment uses 3.13).
* **🔑 API Key**: OpenAI API Key.
* **📦 Libraries**:
    ```bash
    pip install crewai
    ```

## ⚙️ Setup & Usage
1.  **🌐 Environment**: Set your OpenAI API key in the environment variables:
    ```python
    os.environ["OPENAI_API_KEY"] = "your_key_here"
    ```
2.  **📥 Input**: Define your source text in the `my_paragraph` variable.
3.  **▶️ Execution**: Run the `crew.kickoff()` method to initiate the agent collaboration.
4.  **📤 Output**: The final result is printed as a formatted LinkedIn post.

## 📝 Example Output
The system successfully transforms a paragraph about AI in the workplace into a structured post featuring:
* **🪝 Hook**: A compelling start regarding the workplace revolution.
* **💡 Insights**: Strategic points on human-machine collaboration and creative problem-solving.
* **#️⃣ Tags**: Relevant industry hashtags like `#FutureOfWork`, `#Innovation`, and `#AIinBusiness`.
