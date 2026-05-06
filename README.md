# EduAgentQG: Multi-Agent Educational Question Generation

A multi-agent collaborative system for automatic generation and evaluation of K-12 mathematics questions based on AutoGen framework.

## System Architecture

Five specialized agents work collaboratively:

| Agent | Role | Function |
|-------|------|----------|
| **Planner** | Planning | Design question scheme based on educational objectives |
| **Writer** | Generation | Generate specific questions following the plan |
| **Solver** | Evaluation | Assess logical completeness and clarity |
| **Educator** | Expertise | Evaluate knowledge alignment and difficulty matching |
| **Teacher** | Quality Control | Final review and rewrite decisions |

**Workflow**: Input → Planner → Writer → Solver → Educator → Teacher → (rewrite/replan if needed)

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Configure API keys in config.py

# Run question generation
python multi_agent_system_v3.py

# Run evaluation
python eval/unified_evaluation.py
```

## Project Structure

```
EduAgentQG/
├── multi_agent_system_v3.py    # Main system
├── config.py                   # Configuration
├── prompts.py                  # Agent prompts
├── baseline/                   # Baselines (COT, COT-N, ReACT)
├── eval/                       # Evaluation modules
├── tools/                      # Utilities (ablation, visualization)
├── data/                       # Dataset (500 questions)
└── outputs/                    # Generated results
```

## Evaluation Metrics

- **Semantic**: BLEU, METEOR, ROUGE-L, BERTScore
- **Educational**: APCD (Answer-Process Consistency), Question Type Compliance
- **Comparative**: Win Rate vs. baselines

## Results

Performance on 500 mathematics questions (lower is better):

| Method | BLEU↓ | METEOR↓ | ROUGE-L↓ | BERTScore↓ | APCD↓ |
|--------|-------|---------|----------|------------|-------|
| COT | 20.4 | 51.8 | 49.4 | 76.8 | 53.5 |
| COT-N | 25.0 | 55.4 | 48.2 | 78.5 | 56.8 |
| ReACT | 23.1 | 55.5 | 49.2 | 77.8 | 51.2 |
| **EduAgentQG** | **17.34** | **48.28** | **46.63** | **75.22** | **50.60** |

## Requirements

- Python 3.11+
- autogen-agentchat>=0.2.0
- bert-score>=0.3.13
- torch>=1.9.0
