# N8N AI Research Agent Workflow

This n8n workflow creates an AI-powered research agent that receives search queries via webhook, processes them through Perplexity AI, and returns concise 3-sentence summaries.

## Workflow Overview

The workflow consists of 5 nodes that work together to provide intelligent research summaries:

1. **Webhook** - Receives POST requests with search queries
2. **Perplexity AI** - Processes the search query using the "sonar" model
3. **AI Agent** - Summarizes the research results into 3 sentences
4. **OpenRouter Chat Model** - Powers the AI agent with the Kimi model
5. **Respond to Webhook** - Returns the final summary to the requester

## Workflow Flow

```
Webhook → Perplexity AI → AI Agent → Respond to Webhook
                    ↑
            OpenRouter Chat Model
```

## Setup Instructions

### Prerequisites

1. **n8n Instance** - You need a running n8n instance
2. **Perplexity API** - Account with API access
3. **OpenRouter API** - Account with API access

### Required Credentials

1. **Perplexity API Credentials**
   - Credential ID: `k8ew4RGpttxiXPhU`
   - Name: "Perplexity account"

2. **OpenRouter API Credentials**
   - Credential ID: `h1iY80v9vt6e4VXV`
   - Name: "OpenRouter account"

### Installation

1. Import the `workflow.json` file into your n8n instance
2. Configure the required API credentials:
   - Set up Perplexity API credentials
   - Set up OpenRouter API credentials
3. Activate the workflow

## Usage

### API Endpoint

**POST** `/webhook/667ca354-cc10-40fe-896b-08153fad7857`

### Request Format

```json
{
  "searchQuery": "Your research question here"
}
```

### Example Request

```bash
curl -X POST "https://your-n8n-instance.com/webhook/667ca354-cc10-40fe-896b-08153fad7857" \
  -H "Content-Type: application/json" \
  -d '{"searchQuery": "What are the latest developments in artificial intelligence?"}'
```

### Response Format

The workflow returns a concise 3-sentence summary of the research query.

## Node Configuration Details

### Webhook Node
- **Method**: POST
- **Path**: `667ca354-cc10-40fe-896b-08153fad7857`
- **Response Mode**: responseNode

### Perplexity AI Node
- **Model**: sonar
- **Input**: `{{ $json.body.searchQuery }}`
- **Simplify**: true

### AI Agent Node
- **Prompt Type**: define
- **System Message**: "you are a expert research agent. you will fed up information and need to make concise summary. it should be only 3 sentences."
- **Input**: `{{ $json.message }}`

### OpenRouter Chat Model
- **Model**: moonshotai/kimi-vl-a3b-thinking:free

## Customization

### Modifying the Summary Length
To change the summary from 3 sentences, edit the system message in the AI Agent node:

```
"you are a expert research agent. you will fed up information and need to make concise summary. it should be only X sentences."
```

### Changing the AI Model
You can modify the Perplexity model or OpenRouter model by updating the respective node parameters.

### Webhook Path
To change the webhook endpoint, modify the path in the Webhook node configuration.

## Troubleshooting

### Common Issues

1. **Credential Errors**: Ensure both Perplexity and OpenRouter API credentials are properly configured
2. **Webhook Not Responding**: Check that the workflow is activated and the webhook URL is correct
3. **Empty Responses**: Verify that the search query is being passed correctly in the request body

### Debug Mode

Enable debug mode in n8n to see detailed execution logs for each node.

## License

This workflow is provided as-is for educational and development purposes.

## Contributing

Feel free to submit issues or pull requests to improve this workflow.
