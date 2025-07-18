# Multi-Agent Team Collaboration with AutoGen

## 📋 Project Overview

This project implements a hierarchical multi-agent system using Microsoft AutoGen framework, featuring two group chat patterns (both using Round Robin) with embedded Society of Mind sub-teams. The system demonstrates how multiple agents can work together in teams for complex problem-solving scenarios.

## 🏗️ Architecture

### System Structure

```
├── Round Robin Group Chat
│   ├── Project Manager Agent
│   ├── Developer Agent
│   └── Society of Mind Sub-Team 1 (embedded agents)
│       ├── Analyzer Agent
│       ├── Innovator Agent
│       └── Evaluator Agent
│
└── Selector Group Chat (using Round Robin)
    ├── Task Classifier Agent
    ├── Priority Setter Agent
    └── Society of Mind Sub-Team 2 (embedded agents)
        ├── Strategist Agent
        ├── Risk Analyst Agent
        └── Optimizer Agent
```

### Key Components

1. **Round Robin Group Chat**: Agents speak in sequential order
2. **Selector Group Chat**: Also uses Round Robin but with task classification agents
3. **Society of Mind Sub-Teams**: Multiple specialized agents working together within the group chats
4. **Termination Conditions**: Teams stop when "TERMINATE" is mentioned or max turns reached

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- OpenAI API key
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/srini118us/AgnenticAI-AutoGen.git
cd AgnenticAI-AutoGen
```

2. Install required packages:
```bash
pip install pyautogen
pip install python-dotenv
```

3. Set up your API key:
```bash
# Create a .env file
echo "OPENAI_API_KEY=your-api-key-here" > .env
```

## 💻 Usage

### Basic Example

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent
from autogen_ext.models.openai import OpenAIChatCompletionClient
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_agentchat.messages import TextMessage
from autogen_agentchat.conditions import TextMentionTermination

# Setup
model_client = OpenAIChatCompletionClient(model='gpt-4o', api_key=api_key)
termination = TextMentionTermination(text='TERMINATE')

# Create agents
agent = AssistantAgent(
    name='Agent_Name',
    model_client=model_client,
    system_message='Your role description'
)

# Create team
team = RoundRobinGroupChat(
    participants=[agent1, agent2, agent3],
    termination_condition=termination,
    max_turns=10
)

# Run task
task = TextMessage(content='Your task here', source='user')
result = await team.run(task=task)
```

### Running the Complete System

1. Open the Jupyter notebook in the repository
2. Execute all cells in order
3. The system will demonstrate both group chat patterns
4. Observe how Society of Mind sub-teams collaborate

## 🔧 Configuration

### Agent Configuration

```python
agent = AssistantAgent(
    name='Agent_Name',
    model_client=model_client,
    description='Agent description',
    system_message='Define agent behavior and constraints'
)
```

### Team Configuration

```python
team = RoundRobinGroupChat(
    participants=[...],  # List of agents
    termination_condition=termination,
    max_turns=10  # Maximum conversation rounds
)
```

### Termination Options

```python
# Single condition
termination = TextMentionTermination(text='TERMINATE')

# Combined conditions
termination = TextMentionTermination(text='TERMINATE') | MaxMessageTermination(max_messages=8)
```

## 📊 Features

### Round Robin Group Chat
- **Sequential Processing**: Each agent speaks in turn
- **Society of Mind Integration**: Sub-team agents participate in sequence
- **Use Case**: Structured problem-solving with multiple perspectives

### Selector Group Chat
- **Task Classification**: First agent classifies the task
- **Priority Setting**: Second agent sets priority
- **Society of Mind Activation**: Strategic sub-team handles complex tasks
- **Use Case**: Routing tasks based on complexity

### Society of Mind Sub-Teams
- **Embedded Teams**: Agents work as part of the larger group
- **Specialized Roles**: Each agent has a specific function
- **Collaborative Output**: Multiple perspectives on single problem

## 🧪 Testing

The notebook includes two main test scenarios:

1. **Design Task** (Round Robin): Tests collaborative feature design
2. **Scaling Challenge** (Selector): Tests strategic planning for complex problems

## 📝 Example Output

```
==================================================
ROUND ROBIN GROUP CHAT (with Society of Mind Sub-Team 1)
==================================================

user: Design a new mobile app feature for user engagement

Project_Manager: I'll coordinate the team to design an engaging mobile feature.

Developer: I'll implement a gamification system with achievement badges.

Analyzer_SubTeam1: Key components: user motivation, retention metrics, and interaction patterns.

Innovator_SubTeam1: Add AI-powered personalized daily challenges matching user interests.

Evaluator_SubTeam1: Feasible solution with good engagement potential. TERMINATE

Stop reason: Text 'TERMINATE' mentioned
```

## 🐛 Troubleshooting

### Common Issues

1. **Import Errors**: 
   ```bash
   # Make sure you have the correct package
   pip install pyautogen
   ```

2. **API Key Issues**: 
   - Verify your `.env` file exists
   - Check API key is valid
   - Ensure sufficient credits

3. **Async Errors in Jupyter**:
   ```python
   # Use this in Jupyter notebooks
   await main()
   
   # Use this in Python scripts
   asyncio.run(main())
   ```

## 📚 Key Concepts Explained

- **AssistantAgent**: AI-powered agents with specific roles
- **RoundRobinGroupChat**: Agents speak in sequential order
- **TextMessage**: Message format for tasks
- **TextMentionTermination**: Stops chat when specific text appears
- **Society of Mind**: Multiple agents working as a cohesive unit

## 📁 Repository Structure

```
AgnenticAI-AutoGen/
├── README.md                    # This file
├── assignment_solution.ipynb    # Main implementation
├── requirements.txt            # Python dependencies
└── .env                       # API key configuration
```

## 🤝 Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Microsoft Research for the AutoGen framework
- Course instructors for the learning materials
- Marvin Minsky for the Society of Mind concept

---

**Note**: This is an educational project demonstrating multi-agent collaboration using the newer AutoGen API (autogen_agentchat).

**Author**: Srinivas  
**Repository**: [https://github.com/srini118us/AgnenticAI-AutoGen](https://github.com/srini118us/AgnenticAI-AutoGen)  
**Last Updated**: July 2025