# Agentic Ideation Factory

A multi-agent system built with AutoGen Core that dynamically creates AI agents to generate and refine business ideas. This project demonstrates autonomous agent creation, inter-agent collaboration, and distributed ideation workflows.

## Overview

This system consists of a **Creator** agent that dynamically generates specialized **Agent** instances, each with unique characteristics and business interests. These agents collaborate to generate, refine, and improve business ideas through inter-agent communication.

## Architecture

### Core Components

- **`world.py`** - Main orchestration script that initializes the runtime, creates the Creator agent, and manages the multi-agent ideation process
- **`creator.py`** - The Creator agent that dynamically generates new Agent classes based on templates
- **`agent.py`** - Template for creative entrepreneur agents that generate business ideas
- **`messages.py`** - Message routing utilities and data structures for inter-agent communication

## Features

### 🎯 Dynamic Agent Creation
The Creator agent generates new agents on-the-fly with:
- Unique system messages and personalities
- Varied business interests and sectors
- Different risk appetites and creative styles
- Automatic registration with the runtime

### 💡 Collaborative Ideation
- Agents generate business ideas using Agentic AI
- 50% chance of bouncing ideas off other agents for refinement
- Random agent selection for cross-pollination of ideas
- Each agent maintains unique characteristics and preferences

### 🚀 Scalable Architecture
- Built on AutoGen Core's gRPC runtime
- Supports concurrent agent creation and execution
- Configurable number of agents (default: 20)
- Asynchronous message handling

## Prerequisites

- Python 3.8+
- AutoGen Core and AutoGen AgentChat
- OpenAI API key (configured via `.env` file)
- Required dependencies (see `requirements.txt` in parent directory)

## Installation

1. Navigate to the project directory:
```bash
cd 5_autogen
```

2. Install dependencies:
```bash
pip install -r ../requirements.txt
```

3. Set up your environment variables:
```bash
# Create a .env file with your OpenAI API key
OPENAI_API_KEY=your_api_key_here
```

## Usage

### Running the Ideation Factory

Execute the main script to start the multi-agent ideation process:

```bash
python world.py
```

This will:
1. Start the gRPC runtime host
2. Register the Creator agent
3. Create multiple agents dynamically (default: 20)
4. Generate business ideas from each agent
5. Save ideas to `idea{1..n}.md` files

### Configuration

Modify `HOW_MANY_AGENTS` in `world.py` to change the number of agents created:

```python
HOW_MANY_AGENTS = 20  # Change this value
```

### Customizing Agent Behavior

Edit `agent.py` to modify the template agent's:
- System message and personality
- Business interests and sectors
- Risk appetite and creative style
- Collaboration probability (`CHANCES_THAT_I_BOUNCE_IDEA_OFF_ANOTHER`)

## How It Works

1. **Initialization**: The `world.py` script starts a gRPC runtime and registers the Creator agent
2. **Agent Creation**: The Creator receives requests to generate new agents, creates Python code dynamically, and registers them
3. **Idea Generation**: Each agent generates a business idea based on its unique characteristics
4. **Collaboration**: Agents may bounce ideas off each other for refinement (50% probability)
5. **Output**: Ideas are saved to markdown files for review

## Project Structure

```
5_autogen/
├── world.py          # Main orchestration script
├── creator.py         # Creator agent that generates new agents
├── agent.py          # Template agent for business ideation
├── messages.py       # Message routing and utilities
├── tickets.db        # Database (if used)
└── README.md         # This file
```

## Example Output

Each agent generates ideas saved as `idea{number}.md` files containing:
- Unique business concepts
- Sector-specific insights
- Refined ideas (if collaboration occurred)

## Technical Details

### Agent Communication
- Uses AutoGen Core's `RoutedAgent` for message handling
- Implements custom `Message` dataclass for type safety
- Random recipient selection for idea refinement

### Model Configuration
- Default model: `gpt-4o-mini`
- Creator temperature: 1.0 (high creativity)
- Agent temperature: 0.7 (balanced creativity)

### Runtime
- gRPC-based distributed runtime
- Supports concurrent agent execution
- Automatic agent lifecycle management

## Extending the System

### Adding New Agent Types
1. Create a new agent class inheriting from `RoutedAgent`
2. Define unique system message and behavior
3. Register with the Creator or runtime

### Customizing Collaboration
Modify the `find_recipient()` function in `messages.py` to implement custom routing logic.

### Adding Persistence
Extend the system to store agent configurations, ideas, and collaboration history in a database.

## Troubleshooting

### Common Issues

**gRPC connection errors**: Ensure port 50051 is available
```bash
lsof -i :50051  # Check if port is in use
```

**Import errors**: Verify all AutoGen packages are installed
```bash
pip install autogen-core autogen-agentchat autogen-ext
```

**API key errors**: Check your `.env` file configuration

## License

See parent directory LICENSE file.

## Contributing

This is part of an educational project on multi-agent systems. Feel free to experiment and extend the functionality!

## Related Projects

- AutoGen Core: https://github.com/microsoft/autogen
- AutoGen AgentChat: https://github.com/microsoft/autogen-agentchat
