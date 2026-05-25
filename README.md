# AgentEye

AgentEye provides real-time monitoring and analytics for AI agents. Track agent performance, token usage, error rates, and response quality. Get insights and optimization suggestions powered by Xiaomi MiMo V2.5 Pro.

## Features

- **Performance Analytics**
- **Error Tracking**
- **Token Usage Monitor**
- **Quality Scoring**
- **Optimization Tips**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
