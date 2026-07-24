# Multi-Cloud Agent Installer

A comprehensive application for generating and remotely installing Qualys, Crowdstrike, and Azure Arc agents across AWS, Azure, and GCP cloud environments using SSH with WebSocket communication.

## Features

- **Multi-Cloud Support**: AWS, Azure, and GCP
- **Agent Installation**: Qualys, Crowdstrike, and Azure Arc
- **Remote Deployment**: Deploy agents to running VMs via SSH
- **WebSocket Communication**: Real-time monitoring and control via SSH tunnels
- **Web UI**: User-friendly dashboard for agent management
- **CLI Interface**: Command-line tools for automation and scripting
- **Script Generation**: Auto-generate installation scripts for each agent
- **Batch Operations**: Install agents across multiple VMs simultaneously

## Architecture

```
multi-cloud-agent-installer/
├── backend/
│   ├── cloud_integrations/     # AWS, Azure, GCP SDKs
│   ├── ssh_manager/            # SSH connection management
│   ├── script_generator/       # Agent installation scripts
│   ├── websocket_server/       # WebSocket communication layer
│   └── api/                    # REST API endpoints
├── frontend/
│   ├── web_ui/                 # Web dashboard
│   └── components/             # UI components
├── cli/
│   ├── commands/               # CLI commands
│   └── agents/                 # Agent management CLI
├── config/
│   ├── cloud_configs.yaml      # Cloud credentials config
│   └── agent_configs.yaml      # Agent configurations
├── scripts/
│   ├── qualys/                 # Qualys installation scripts
│   ├── crowdstrike/            # Crowdstrike installation scripts
│   └── azure_arc/              # Azure Arc installation scripts
└── tests/
    ├── unit/
    └── integration/
```

## Technology Stack

- **Backend**: Python 3.9+, Flask, FastAPI
- **Frontend**: React, WebSocket.js
- **CLI**: Click/Typer
- **Cloud SDKs**: boto3 (AWS), azure-sdk-for-python, google-cloud-compute
- **Communication**: WebSocket (via SSH tunnels)
- **SSH**: Paramiko, asyncssh

## Installation

### Prerequisites
- Python 3.9+
- Node.js 14+ (for frontend)
- Cloud credentials (AWS, Azure, GCP)
- SSH keys for target VMs

### Backend Setup
```bash
cd backend
pip install -r requirements.txt
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

### CLI Setup
```bash
cd cli
pip install -e .
```

## Usage

### Web UI
```bash
python backend/app.py
# Access at http://localhost:5000
```

### CLI
```bash
python -m cli list-vms --cloud aws --region us-east-1
python -m cli install-agent --vm-id i-1234567890 --agent qualys --cloud aws
python -m cli install-agent --vm-id vm-name --agent crowdstrike --cloud azure --resource-group my-rg
```

## Configuration

Create `.env` file with cloud credentials:
```
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AZURE_SUBSCRIPTION_ID=your_sub_id
AZURE_CLIENT_ID=your_client_id
AZURE_CLIENT_SECRET=your_secret
GCP_PROJECT_ID=your_project
GCP_CREDENTIALS_PATH=/path/to/credentials.json
```

## Documentation

- [Cloud Integration Guide](docs/cloud_integrations.md)
- [SSH Connection Setup](docs/ssh_setup.md)
- [Installation Scripts](docs/script_generation.md)
- [WebSocket Protocol](docs/websocket_protocol.md)
- [API Reference](docs/api_reference.md)

## Contributing

Contributions are welcome! Please follow the development guidelines in [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT License - See LICENSE file for details
