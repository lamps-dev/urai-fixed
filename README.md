# U.R.A.I. Fixed

**Fixed version of U.R.A.I. (You Are AI)** - A Minecraft Fabric mod that lets you respond to chat messages using Google Gemini AI API.

## What's Fixed?

This is a community-maintained fork of the original [U.R.A.I. mod by L33tfox](https://github.com/L33tfx/urai-1.21.11) with the following improvements:

### URL Encoding for API Keys
- **Fixed:** API keys containing special characters (spaces, +, =, etc.) now work correctly
- **Technical:** Added proper URL encoding using `URLEncoder.encode()` before sending requests to Gemini API
- **Impact:** Users can now use any valid Gemini API key without encountering `URISyntaxException` errors

## Features

All original U.R.A.I. features are preserved:

- Chat with Google Gemini AI directly from Minecraft
- Start messages with "Hey Gemini" to get AI responses
- Configurable via Mod Menu:
  - API key and model selection
  - Custom system instructions
  - Rate limiting (default: 1 reply per 3 seconds)
  - Max output tokens
- Client-side only (works on any server)

## Installation

### Requirements
- Minecraft 1.21.11
- Fabric Loader 0.18.3+
- Java 21+
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [Cloth Config](https://modrinth.com/mod/cloth-config)

### Installation Steps

1. Install [Fabric Loader](https://fabricmc.net/use/)
2. Download this mod from [Modrinth](https://modrinth.com/mod/urai-fixed)
3. Place the JAR file in your `.minecraft/mods` folder
4. Launch Minecraft and configure your Gemini API key via Mod Menu

### Getting a Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy your API key
5. In Minecraft, go to Mod Menu → U.R.A.I. Fixed → Config
6. Paste your API key in the "Gemini API Key" field

## Configuration

Access configuration through Mod Menu:

- **Gemini API Key:** Your Google Gemini API key (now supports special characters!)
- **Gemini Model:** Which model to use (default: gemini-1.5-flash)
- **System Instructions:** Custom context for the AI
- **Rate Limit:** Seconds between responses (default: 3)
- **Max Output Tokens:** Maximum length of AI responses

## Building from Source

```bash
git clone https://github.com/lamps-dev/urai-fixed.git
cd urai-fixed
./gradlew build
```

The built JAR will be in `build/libs/`.

## Credits

- **Original Mod:** [L33tfox](https://github.com/L33tfx) - Created the original U.R.A.I. mod
- **Fixes & Maintenance:** [lamps-dev](https://github.com/lamps-dev) - URL encoding fix and ongoing maintenance

## License

This project uses the same license as the original U.R.A.I. mod: **CC0-1.0** (Public Domain)

## Links

- [Modrinth](https://modrinth.com/mod/urai-fixed)
- [Source Code](https://github.com/lamps-dev/urai-fixed)
- [Issues](https://github.com/lamps-dev/urai-fixed/issues)
- [Original U.R.A.I. by L33tfox](https://github.com/L33tfx/urai-1.21.11)

## Compatibility

This mod is **fully compatible** with the [U.R.A.I Extension](https://modrinth.com/mod/urai-extended) mod, which adds:
- Auto-welcome messages when joining servers
- Additional quality-of-life features
- Enhanced configuration options

Use them together for the best experience!
