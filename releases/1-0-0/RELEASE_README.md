# Wormtongue — AI Meeting Notes

Wormtongue records your meetings, transcribes them in real-time, and generates AI-powered summaries with action items.

## Installation

1. Download `Wormtongue-mac-arm64.zip` from the latest release
2. Unzip the file
3. Drag `Wormtongue.app` to your Applications folder
4. On first launch, right-click the app and select **Open** (required because the app is not signed with an Apple Developer certificate)
5. Click **Open** in the dialog that appears
6. Grant microphone access when prompted

After the first launch, you can open the app normally by double-clicking.

## Requirements

- macOS (Apple Silicon)
- AWS credentials configured in `~/.aws/credentials` with access to:
  - AWS Transcribe Streaming
  - AWS Bedrock (Claude model)

## How to Use

1. **Select a meeting type** — Default, One on One, Feature, Team Standup, or Custom
2. **Enter a meeting name** (optional — defaults to the meeting type)
3. **Choose your microphone** and use the Test Mic button to verify it's working
4. **Click Start Recording** — you'll see live transcription as people speak
5. **Click Stop Recording** when the meeting ends
6. **Review the AI summary** — it's tailored to the meeting type you selected

## Meeting Types

| Type | What the AI focuses on |
|------|----------------------|
| Default | General summary, key decisions, action items |
| One on One | Feedback, career development, blockers, follow-ups |
| Feature | Technical approach, requirements, timeline, dependencies |
| Team Standup | Per-person status updates, blockers, completed items |
| Custom | You write the prompt — ask the AI anything about the transcript |

You can edit existing prompts or create new ones from the **Manage Prompts** link in the app.

## Where Are My Files?

Everything is saved to `~/WormtongueMeetings/`:

- **Meeting Notes/** — Transcript (`.json`) and AI summary (`.txt`) for each meeting
- **Prompts/** — Your meeting type prompts (editable, persists across app updates)

## Troubleshooting

**App won't open:** Right-click → Open on first launch. macOS blocks unsigned apps by default.

**No transcription appearing:** Check that your microphone is working with the Test Mic button. Make sure you've granted microphone permission in System Preferences → Security & Privacy → Microphone.

**AWS authentication error:** Verify your credentials in `~/.aws/credentials`. If using SSO or temporary credentials, make sure they haven't expired.

**AI summary failed:** Check that AWS Bedrock is enabled in your AWS account and your credentials have access to the Claude model.

## Uninstall

1. Delete `Wormtongue.app` from Applications
2. Optionally delete `~/WormtongueMeetings/` if you no longer need your meeting notes and prompts
