# 📋 Job Posting Generator

An AI crew that automates the creation of comprehensive job postings. Agents research industry standards, analyze company culture, and generate tailored job descriptions with requirements, responsibilities, and benefits.

## ✨ Features

- Research-driven job description generation
- Industry standards analysis
- Company culture integration
- YAML-based configuration
- Structured output with requirements and benefits

## 📋 Prerequisites

- **Python** 3.10 or higher (recommended: 3.10–3.12)
- **UV** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/)) — or use `pip`
- API keys as listed below

## 🚀 Installation

1. **Clone or download** this project:
   ```bash
   git clone <repo-url>
   cd job-posting
   ```

2. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

3. **Set your API keys** in the `.env` file (see Configuration below)

4. **Install dependencies**:
   ```bash
   uv sync
   ```

## ⚙️ Configuration

Create a `.env` file with the following variables:

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key (https://platform.openai.com/api-keys) |

## ▶️ Usage

Run the project:
```bash
uv run python -m job_posting.main
```

## 📁 Project Structure

```
job-posting/
├── .env.example          # Environment variables template
├── .gitignore            # Git ignore rules
├── pyproject.toml        # Dependencies and project config
├── README.md             # This file
└── src/
    └── job_posting/
        ├── __init__.py
        ├── main.py       # Entry point
        ├── crew.py       # Crew definition
        └── config/
            ├── agents.yaml  # Agent configurations
            └── tasks.yaml   # Task configurations
```

## 🔍 How It Works

1. **Research Phase**: Agents research the role, industry standards, and market conditions
2. **Analysis Phase**: Agents analyze company culture and requirements
3. **Generation Phase**: A comprehensive job posting is created with all sections
4. **Output**: A well-formatted job description ready to publish

## 🤖 Model

This project uses **GPT-4o** by default. You can modify the model in the configuration files.

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `uv sync` to install dependencies |
| API key errors | Check your `.env` file has valid API keys |
| Rate limiting | Add delays or switch to a different model |
| Python version error | Use Python 3.10–3.12 |
| `uv` not found | Install UV: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

## 📄 License

This project is released under the MIT License.

---

*Built with [CrewAI](https://github.com/crewAIInc/crewAI) — Platform for Multi AI Agents Systems*
