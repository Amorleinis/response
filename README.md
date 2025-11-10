# Threat Response Engine

**Standalone Incident Management and Response Orchestration**

## Overview

The Threat Response Engine provides comprehensive incident response capabilities including:
- Incident creation and management
- Response playbook execution
- Evidence collection and chain of custody
- Stakeholder notifications
- SLA tracking

## Features

- ✅ **Incident Management**: Create, track, and manage security incidents
- ✅ **Playbook Execution**: Automated response workflows
- ✅ **Evidence Collection**: Secure evidence handling
- ✅ **Notifications**: Multi-channel stakeholder alerts
- ✅ **SLA Tracking**: Response time monitoring
- ✅ **Case Management**: Complete incident lifecycle

## Installation

```powershell
cd c:\Users\allue\OneDrive\Desktop\datasets\response
pip install -e .
```

## Quick Start

```python
from response import ThreatResponseEngine

engine = ThreatResponseEngine(db_path="./data/response.db")

# Create incident
incident = engine.create_incident(
    title="Malware Detection",
    description="Ransomware detected on workstation",
    severity="CRITICAL",
    incident_type="malware",
    affected_assets=["workstation-123"]
)

print(f"Incident ID: {incident['incident_id']}")

engine.close()
```

## License

MIT License
