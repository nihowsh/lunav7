# Luna Discord Bot - Project Documentation

## Overview
Luna is a comprehensive Discord moderation and utility bot featuring:
- Advanced moderation commands
- Multi-platform video downloading (YouTube, TikTok, Instagram, RedGifs)
- Selfbot mass DM functionality with friend request handling
- Auto-moderation with spam/raid protection
- Invite tracking with role rewards
- Server cloning capabilities
- **NEW:** Automated RedGifs content fetcher with scheduling

## Recent Changes

### November 15, 2025
- **Fixed selfbot DM issue**: Selfbot now automatically sends friend requests to non-friends before attempting to DM them, solving the "Wave" requirement problem
- **Added RedGifs Auto-Poster**: New `/redgifsauto` command with full scheduling support
  - Fetch and post videos from RedGifs niches or user accounts
  - Schedule automatic posting every X hours
  - Download and post 1-20 videos per batch
  - Manual trigger option
- **Fixed YouTube downloads**: Updated yt-dlp binary to latest version to bypass YouTube signature verification issues
- **Optimized video compression**: Using fast ffmpeg presets for 10x speed improvement

### Previous Updates
- Set up GitHub integration for version control
- Optimized video compression with ffmpeg fast encoding
- Updated yt-dlp to fix download failures
- Added .python-version and render.yaml for Render deployment

## Key Features

### 1. Selfbot Mass DM (Fixed)
**Problem Solved**: Messages weren't being sent to users who aren't friends
**Solution**: Bot now automatically:
1. Opens DM channel
2. Checks if user is a friend
3. Sends friend request if not friends (with 2-second wait)
4. Attempts to send the message

The selfbot feature works through a trigger file system in `bot.js` that:
- Logs in with user token
- Fetches server members
- Sends DMs with intelligent delays (12-35 seconds between messages, 3-8 minutes per 10 messages)
- Handles friend requests automatically for non-friends

### 2. RedGifs Auto-Poster (NEW)
Command: `/redgifsauto`

**Subcommands:**
- `/redgifsauto add` - Set up a new auto-poster
  - `url`: RedGifs niche or user URL
  - `channel`: Channel to post videos in
  - `count`: Number of videos per post (1-20, default: 10)
  - `interval`: Hours between posts (1-168, default: 6)
  
- `/redgifsauto list` - View all active schedulers
- `/redgifsauto remove` - Delete a scheduler by ID
- `/redgifsauto toggle` - Enable/disable a scheduler
- `/redgifsauto trigger` - Manually run a scheduler now

**Examples:**
```
/redgifsauto add url:https://www.redgifs.com/niches/indian-sissy channel:#nsfw count:10 interval:6
/redgifsauto add url:https://www.redgifs.com/users/luciferron channel:#videos count:15 interval:12
```

**How it works:**
1. Fetches videos from RedGifs API using the specified niche or user
2. Downloads each video to temp directory
3. Posts to the specified channel with title
4. Cleans up temp files after posting
5. Skips videos larger than 25MB (Discord limit)
6. Runs every minute checking if it's time to post

### 3. Video Download System
Supports multiple platforms:
- YouTube (shorts and regular videos)
- TikTok
- Instagram
- RedGifs

**Recent fixes:**
- Updated yt-dlp binary to latest version (fixes YouTube blocks)
- Simplified download parameters to avoid signature verification
- Added filesize filter to prefer videos under 50MB

## Project Architecture

### Core Files
- `bot.js` - Main bot logic, selfbot DM handler, schedulers
- `database.js` - Sequelize models for all features
- `botCommands/` - Slash command files
  - `downloadvideo.js` - Multi-platform video downloading
  - `massdm.js` - Traditional mass DM (bot client)
  - `redgifsauto.js` - NEW RedGifs scheduler commands
  - Other moderation commands

### Database Models
- `Warnings` - User warning records
- `ServerTemplates` - Server cloning templates
- `AttachmentRules` - Attachment validation rules
- `AutoModConfig` - Auto-moderation settings
- `WordFilter` - Blacklisted words
- `ScheduledMentions` - Scheduled @everyone mentions
- `LogSettings` - Logging channel config
- `RedGifsSchedule` - NEW RedGifs auto-posting schedules

### Key Technologies
- discord.js - Main bot client
- discord.js-selfbot-v13 - User automation (selfbot)
- yt-dlp-exec - Video downloads
- ffmpeg-static - Video compression
- axios - HTTP requests
- sequelize + sqlite3 - Database

## Deployment

### Development (Replit)
- Runs on Node.js with workflow "Discord Bot"
- Uses environment variable `BOT_TOKEN`
- Database: SQLite (database.sqlite)

### Production (Render)
- Configured via `render.yaml`
- Python 3.11 specified in `.python-version`
- Auto-deploys from GitHub

## Environment Variables
- `BOT_TOKEN` - Discord bot token (required)
- `OWNER_ID` - Bot owner Discord ID
- `PASSCODE` - Passcode for restricted commands
- `HEARTBEAT_CHANNEL` - Channel name for heartbeat logs
- `HEARTBEAT_INTERVAL_MS` - Heartbeat interval (default: 3 hours)

## User Preferences
- Fast, efficient code
- Comprehensive features with proper error handling
- Automated scheduling for content posting
- Clean, well-documented solutions

## GitHub
Repository: https://github.com/nihowsh/lunav5

## Notes
- Selfbot functionality (mass DM) uses user tokens and should be used carefully to avoid Discord TOS violations
- RedGifs auto-poster respects Discord's 25MB file size limit
- Video compression optimized for server environments with fast presets
- All schedulers run every minute checking their intervals
