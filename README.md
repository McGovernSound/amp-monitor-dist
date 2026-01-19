Welcome to Amp Monitor!

This program allows users to control and montior d&b amplifiers.

This program currently supports all RJ45 enabled d&b Audiotechnik amplifiers. Support for controlling Meyer Sound Galaxy processors is coming soon.

Any questions or feedback should be sent to McGovernSound@gmail.com

# Stream Deck & Bitfocus Companion Setup Guide

This guide will help you set up your Stream Deck or Bitfocus Companion to control your d&b amplifiers through the Amp Monitor application.

## 🚀 Quick Start

The Amp Monitor application runs a local HTTP server on port **3141**. You can send commands to this server from any software that supports HTTP requests.

### 1. Get your IDs
Every Amplifier and Group has a unique ID (UUID). You need these IDs to target your commands.
- Open Amp Monitor.
- Click the **API** button in the header.
- Use the link provided (or go to `http://localhost:3141/api/state` in your browser) to see a list of all your connected Amps and Groups with their IDs.

### 2. Setting up Bitfocus Companion (Recommended)
Companion is the standard for pro-audio control.
- Add the **"Generic: HTTP Requests"** instance in Companion.
- Create a button and add the action: **"POST (JSON Body)"**.
- **URL**: `http://localhost:3141/api/control`
- **JSON Body**:
  ```json
  {
    "type": "toggle-mute-group",
    "groupId": "YOUR-GROUP-UUID-HERE"
  }
  ```

### 3. Setting up Elgato Stream Deck Software
If you aren't using Companion, you can use the official Elgato software.
- Install the **"API Ninja"** or **"API Request"** plugin from the Stream Deck Store (or use the built-in "Website" action, though it is less flexible).
- Set the request type to **POST**.
- **URL**: `http://localhost:3141/api/control`
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "type": "toggle-mute-channel",
    "ampId": "YOUR-AMP-UUID-HERE",
    "channel": "A"
  }
  ```

---

## 🛠 Available API Commands

All control requests must be sent as a **POST** to `http://localhost:3141/api/control`.

| Action | Payload Example |
| :--- | :--- |
| **Toggle Channel Mute** | `{"type": "toggle-mute-channel", "ampId": "...", "channel": "A"}` |
| **Set Channel Mute** | `{"type": "set-mute-channel", "ampId": "...", "channel": "B", "state": true}` |
| **Toggle Group Mute** | `{"type": "toggle-mute-group", "groupId": "..."}` |
| **Set Group Mute** | `{"type": "set-mute-group", "groupId": "...", "state": false}` |

---

## ❓ Troubleshooting

- **Server Not Found**: Ensure the Amp Monitor desktop application is actually open. The API server only runs while the app is active.
- **Port Conflict**: If port `3141` is used by another app, the API will fail to start. Check the terminal/logs if you suspect a conflict.
- **Network Access**: By default, the API is accessible from `localhost`. If you want to control it from another computer on the network, use the IP address of the computer running Amp Monitor (e.g., `http://192.168.1.50:3141/api/control`).
