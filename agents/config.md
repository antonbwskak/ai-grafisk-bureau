# Agent Workflow Configuration

## Environment Variables

```bash
# Google Workspace
GOG_ACCOUNT=antonbwehding@gmail.com
GOG_KEYRING_PASSWORD=gog123

# OpenClaw
CLAWVAULT_PATH=~/vault

# Discord (already configured)
```

## Agent Setup

### Scout (Lead Agent)
- **Tool:** gog (gmail), web_search, browser
- **Task:** Find leads, cold outreach

### Intake (Brief Agent)
- **Tool:** gog (gmail, calendar), message (discord)
- **Task:** Collect customer requirements

### Creator (Design Agent)
- **Tool:** browser, image analysis, file management
- **Task:** Generate designs

### Courier (Delivery Agent)
- **Tool:** gog (gmail, drive), file management
- **Task:** Deliver files, follow up

### Backbone (Operations)
- **Tool:** gog, cron, exec
- **Task:** Scheduling, automation

## Usage

```bash
# Check agent status
clawvault task list

# Update dashboard
clawvault kanban sync
```
