# Time Announcement
Automated time announcement setup for macOS.

## Files
- **launch_agents/** – LaunchAgents (.plist)
- **apps/** – Automator apps (AnnounceTime-1x / AnnounceTime-2x)

## Usage
Stop / Start:
```bash
launchctl unload -w ~/Library/LaunchAgents/com.moto.announcetime-1x.plist
launchctl load -w ~/Library/LaunchAgents/com.moto.announcetime-1x.plist
```

Temporarily stop for 1 hour:
```bash
launchctl unload -w ~/Library/LaunchAgents/com.moto.announcetime-1x.plist && sleep 3600 && launchctl load -w ~/Library/LaunchAgents/com.moto.announcetime-1x.plist &
```

