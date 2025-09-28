# BranchAI Privacy Policy

## Overview
BranchAI – GPT & AI Inline Chat Extension is a Chrome extension that provides AI-powered assistance on any website by allowing you to select text and start contextual conversations with multiple AI providers. This privacy policy explains how we handle your data and what information is collected, stored, and transmitted.

## Data Collection and Usage
BranchAI uses the following information:

### 1. **API Keys and Credentials**
- **API Keys**: Your API keys for OpenAI, Anthropic, Google, DeepSeek, and custom APIs are stored locally in your browser using Chrome's secure storage with AES-GCM encryption
- **Key Metadata**: Key names, providers, models, and expiration settings are stored locally for configuration purposes
- **Encryption**: All API keys are encrypted using browser-native Web Crypto API before storage
- **Transmission**: API keys are only used to authenticate with the respective AI provider APIs and are never transmitted to our servers

### 2. **Selected Text and Context**
- **Highlighted Text**: When you select text on any website and create an AI conversation, the selected text is used as context for the AI conversation
- **Website Context**: The extension can access the text content of web pages where you make selections to provide better context
- **Conversation Data**: Your messages and AI responses in branch conversations are processed locally and sent only to the AI provider you've configured
- **Context Preservation**: Selected text becomes system context for maintaining conversation continuity

### 3. **Usage Analytics and Tracking** (Optional)
- **Usage Statistics**: If enabled, the extension tracks API usage including request counts, token usage, and estimated costs
- **Provider Analytics**: Separate tracking for each AI provider you use
- **Usage Limits**: Daily and monthly usage limits are monitored to prevent unexpected charges
- **Data Retention**: Usage data is stored locally for up to 90 days and can be cleared at any time

### 4. **Configuration Settings**
- **Extension Preferences**: Your settings for default API keys, auto-switch behavior, and UI preferences
- **Usage Limits**: Daily and monthly spending, request, and token limits you've configured
- **Custom Endpoints**: Any custom API endpoints you've configured for specific providers
- **Model Preferences**: Your preferred AI models for each provider

### 5. **Temporary Data**
- **Chat History**: AI conversation history is stored temporarily in your browser's local storage while the conversation is active
- **UI State**: Floating button positions, popup dimensions, and interface state are stored temporarily
- **Session Data**: Current conversation context and selected text are maintained during your browsing session
- **Website Data**: Text content from web pages is accessed only when you make selections and is not permanently stored

## Data Sharing and Transmission

### What We DON'T Do:
- We do not collect, store, or have access to your conversations or API keys on our servers
- We do not use analytics services, tracking pixels, or third-party data collection
- We do not sell, rent, or share your personal data with third parties
- We do not maintain any external servers that process your data

### What We DO Transmit:
- **AI Provider APIs**: Your conversations and selected text from any website are sent directly to the AI provider APIs (OpenAI, Anthropic, Google, DeepSeek) using your personal API keys
- **HTTPS Encryption**: All API communications use HTTPS encryption
- **No Intermediary**: Data goes directly from your browser to the AI provider - we don't act as an intermediary
- **Website Content**: Only the text you explicitly select is transmitted to AI providers

## Data Security

### Encryption and Storage:
- **API Key Encryption**: All API keys are encrypted using AES-GCM 256-bit encryption before storage
- **Local Storage Only**: All data is stored locally in your browser using Chrome's secure storage APIs
- **No External Servers**: We maintain no servers that could be compromised or accessed
- **Secure Communication**: All API calls use HTTPS encryption

### Access Control:
- **Browser-Only Access**: Only the extension running in your browser can access your data
- **No Remote Access**: We cannot access your data remotely
- **User Control**: You can delete all data at any time through the extension settings

## Data Retention and Deletion

### Automatic Cleanup:
- **Expired API Keys**: Automatically deleted when they reach their expiration date
- **Old Usage Data**: Usage history older than 90 days is automatically cleaned up
- **Temporary Data**: Chat history and UI state are cleared when you close the browser

### Manual Deletion:
- **API Keys**: Can be deleted individually or all at once through the extension options
- **Usage Data**: Can be cleared through the usage dashboard
- **All Data**: Complete data reset available in extension settings

## Your Rights and Controls

### Data Control:
- **View Your Data**: Access all stored data through the extension's options page
- **Delete Data**: Remove individual API keys, usage history, or all data
- **Export Data**: Download your usage statistics and configuration settings
- **Disable Tracking**: Turn off usage tracking while keeping core functionality

### Privacy Settings:
- **Usage Tracking**: Can be disabled in the extension settings
- **Auto-Switch**: Control whether the extension rotates between API keys
- **Data Retention**: Adjust how long usage data is kept

## Third-Party Services

### AI Providers:
- **OpenAI**: Your data is subject to OpenAI's privacy policy when using their API
- **Anthropic**: Your data is subject to Anthropic's privacy policy when using their API
- **Google**: Your data is subject to Google's privacy policy when using their API
- **DeepSeek**: Your data is subject to DeepSeek's privacy policy when using their API

### Browser Storage:
- **Chrome Storage API**: We use Chrome's built-in storage APIs for data persistence
- **Local Storage**: Data is stored locally on your device and synced across your Chrome browsers if sync is enabled

## Children's Privacy
This extension is not intended for children under 13. We do not knowingly collect personal information from children under 13.

## Changes to This Policy
We may update this privacy policy from time to time to reflect changes in our practices or for other operational, legal, or regulatory reasons. Significant changes will be communicated through:
- Extension update notifications
- Updated privacy policy with clear change dates
- In-extension notifications for major changes

## Contact Information
If you have questions about this privacy policy, our data practices, or want to exercise your rights regarding your data, please contact us at:

- **Email**: [devbozkan@gmail.com]

## Compliance
This privacy policy is designed to comply with:
- Chrome Web Store Developer Program Policies
- General Data Protection Regulation (GDPR)
- California Consumer Privacy Act (CCPA)
- Other applicable privacy laws and regulations

---

**Last Updated**: January 2025
**Extension Version**: 1.0.0

---

*This privacy policy is effective as of the date listed above and applies to all users of the BranchAI Chrome extension.*
