# Multi-Agent Team Collaboration with AutoGen

## 📋 Project Overview

This project implements a hierarchical multi-agent system using Microsoft AutoGen framework, featuring two distinct group chat patterns (Round Robin and Selector) with embedded Society of Mind sub-teams. The system demonstrates advanced agent coordination patterns for complex problem-solving scenarios.

## 🏗️ Architecture

### System Structure

```
├── Round Robin Group Chat
│   ├── Project Manager Agent
│   ├── Developer Agent
│   └── Society of Mind Sub-Team 1
│       ├── Analyzer Agent
│       ├── Innovator Agent
│       └── Evaluator Agent
│
└── Selector Group Chat
    ├── Task Classifier Agent
    ├── Priority Setter Agent
    └── Society of Mind Sub-Team 2
        ├── Strategist Agent
        ├── Risk Analyst Agent
        └── Optimizer Agent
```

### Key Components

1. **Round Robin Group Chat**: Agents speak in sequential order, ensuring equal participation
2. **Selector Group Chat**: Uses intelligent selection logic to choose the most appropriate agent based on task requirements
3. **Society of Mind Sub-Teams**: Multiple specialized agents working together as collective intelligence units

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- OpenAI API key (or compatible LLM API)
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
```

3. Set up your API key:
```python
# Option 1: Environment variable (recommended)
export OPENAI_API_KEY='your-api-key-here'

# Option 2: Direct in code (not recommended for production)
config_list = [{
    "model": "gpt-4o",
    "api_key": "your-api-key-here"
}]
```

## 💻 Usage

### Basic Example

```python
# Initialize the system
from autogen import AssistantAgent, UserProxyAgent, GroupChat, GroupChatManager

# Create configuration
config_list = [{
    "model": "gpt-4o",
    "api_key": os.environ.get("OPENAI_API_KEY")
}]

llm_config = {
    "config_list": config_list,
    "temperature": 0.7,
}

# Test Round Robin Group
test_round_robin_group("Design a new mobile app feature for user engagement")

# Test Selector Group  
test_selector_group("Analyze scaling our system to handle 10x users")
```

### Running the Complete System

1. Open the Jupyter notebook in the repository
2. Execute all cells in order
3. The system will demonstrate both group chat patterns
4. Observe how Society of Mind sub-teams collaborate internally

## 🔧 Configuration

### Agent Customization

Each agent can be customized through its system message:

```python
agent = AssistantAgent(
    name="Agent_Name",
    system_message="Define the agent's role and behavior here",
    llm_config=llm_config,
)
```

### Group Chat Settings

- `max_round`: Maximum number of conversation rounds
- `speaker_selection_method`: "round_robin", "random", or custom function
- `messages`: Initial messages (usually empty list)

### Docker Configuration

To avoid Docker requirements, set `code_execution_config=False` for all UserProxyAgents:

```python
user_proxy = UserProxyAgent(
    name="User",
    code_execution_config=False,  # Disables Docker requirement
    human_input_mode="NEVER",
)
```

## 📊 Features

### Round Robin Group Chat
- **Sequential Processing**: Each agent speaks in turn
- **Predictable Flow**: Project Manager → Developer → Society of Mind Team
- **Best For**: Structured tasks requiring input from all perspectives

### Selector Group Chat
- **Dynamic Selection**: Agents chosen based on task requirements
- **Intelligent Routing**: Complex tasks automatically routed to Society of Mind team
- **Best For**: Varied tasks requiring different expertise levels

### Society of Mind Integration
- **Collective Intelligence**: Multiple agents work together as one unit
- **Internal Collaboration**: Sub-team agents discuss before providing unified response
- **Hierarchical Structure**: Sub-teams appear as single agents to parent groups

## 🧪 Testing

Run the provided test cases to see the system in action:

1. **Design Task** (Round Robin): Tests sequential collaboration on creative tasks
2. **Scaling Challenge** (Selector): Tests intelligent routing for complex problems

## 📝 Example Output

```
==================================================
ROUND ROBIN GROUP CHAT (with Society of Mind Sub-Team 1)
==================================================

Project_Manager: I'll coordinate this mobile app feature design...
Developer: From a technical perspective, we could implement...
SubTeam1_Manager: [Internal collaboration between Analyzer, Innovator, and Evaluator]
  - Analyzer: Breaking down user engagement metrics...
  - Innovator: Proposing gamification features...
  - Evaluator: Assessing implementation feasibility...
```

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### For Bug Fixes or Features:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

### For Documentation:
- Fix typos or clarify instructions
- Add examples or use cases
- Improve code comments

### For Questions or Discussions:
- Open an issue with the "question" label
- Join discussions in existing issues

## 📚 References

- [Microsoft AutoGen Documentation](https://microsoft.github.io/autogen/)
- [AutoGen GitHub Repository](https://github.com/microsoft/autogen)
- [Society of Mind Theory](https://en.wikipedia.org/wiki/Society_of_Mind)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Microsoft Research for the AutoGen framework
- Marvin Minsky for the Society of Mind concept
- The AutoGen community for documentation and examples

## 🐛 Troubleshooting

### Common Issues

1. **Docker Error**: 
   ```python
   # Add to all UserProxyAgents:
   code_execution_config=False
   ```

2. **API Key Issues**: 
   - Verify your API key is valid
   - Check you have sufficient credits
   - Ensure the key has access to the model (gpt-4o)

3. **Import Errors**: 
   ```bash
   # Make sure you install the correct package:
   pip install pyautogen  # ✓ Correct
   # NOT: pip install autogen
   ```

4. **Module Not Found**:
   ```bash
   # Uninstall any conflicting packages:
   pip uninstall autogen pyautogen -y
   pip install pyautogen
   ```

### Getting Help

- Check the [Issues](https://github.com/srini118us/AgnenticAI-AutoGen/issues) section
- Review [AutoGen Documentation](https://microsoft.github.io/autogen/)
- Ensure you're using compatible versions of all dependencies

## 📁 Repository Structure

```
AgnenticAI-AutoGen/
├── README.md                 # This file
├── multi_agent_team.ipynb   # Main Jupyter notebook with implementation
├── requirements.txt         # Python dependencies (if applicable)
└── LICENSE                  # MIT License
```

## 🎯 Use Cases

This multi-agent system can be adapted for:

- **Software Development**: Code review, architecture design, implementation planning
- **Business Strategy**: Market analysis, risk assessment, strategic planning
- **Content Creation**: Blog posts, marketing materials, technical documentation
- **Problem Solving**: Complex analytical tasks, research projects, decision making
- **Education**: Interactive learning, concept explanation, tutorial creation

## 📈 Future Enhancements

- Add more specialized agents for specific domains
- Implement memory persistence across sessions
- Create web interface for easier interaction
- Add support for other LLM providers (Anthropic, Cohere, etc.)
- Implement agent learning from conversation history

---

**Note**: This is an educational project demonstrating multi-agent collaboration patterns. Adjust agent behaviors and group configurations based on your specific use case.

**Author**: Srinivas  
**Repository**: [https://github.com/srini118us/AgnenticAI-AutoGen](https://github.com/srini118us/AgnenticAI-AutoGen)  
**Last Updated**: July 2025