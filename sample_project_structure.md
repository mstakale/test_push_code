GenAI-Boilerplate/
├── config/
│   ├── model_config.yaml
│   ├── prompt_templates.yaml
│   └── logging_config.yaml
│
├── src/
│   ├── llm/
│   │   ├── base.py
│   │   ├── openai_client.py
│   │   ├── claude_client.py
│   │   └── utils.py
│   │
│   ├── prompt_engineering/
│   │   ├── templates.py
│   │   ├── few_shot.py
│   │   └── chain.py
│   │
│   ├── utils/
│   │   ├── rate_limiter.py
│   │   ├── token_counter.py
│   │   ├── cache.py
│   │   └── logger.py
│   │
│   └── handlers/error_handler.py
│
├── data/
├── examples/
├── notebooks/
├── logs/
├── test_setup.py
├── requirements.txt
├── .env.example
└── .gitignore