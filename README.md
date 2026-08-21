Discord bot-based server nuker with channel/role/emoji deletion and message flooding.

- Deletes all channels, roles, and custom emojis from a guild
- Creates new channels and floods them with a configurable number of messages
- Threaded for speed (200 concurrent workers)
- Red text output (very important)

## Requirements

- Python 3.8+
- A Discord Bot Token with the following permissions in the target server:
  - `Manage Channels`
  - `Manage Roles`
  - `Manage Emojis`
  - `Send Messages`
  - `Read Message History`

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/youruser/discord-nuke.git
   cd discord-nuke
