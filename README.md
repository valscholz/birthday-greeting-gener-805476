# Rogan-Inspired Birthday Message Agent

Users want a quick, funny, and personalized birthday message that evokes the conversational, curious, fitness-and-comedy vibe associated with Joe Rogan, centered on a user-provided topic. The agent must generate this safely and compliantly without impersonating or claiming affiliation, while allowing users to control tone, length, and personalization in a single session.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
