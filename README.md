# Flutter/Firebase SaaS Template

A modern Flutter/Firebase SaaS template using streaming authentication and real-time data patterns with Riverpod state management.

## Setup & Initialization

### Dart MCP Server
Enable the built-in Dart MCP server in VS Code for enhanced AI context:

```json
{
    "dart.mcpServer": true
}
```

The MCP server activates automatically when you open a Dart project and provides enhanced AI context for development.

### Project Initialization

```bash
# Use Dart MCP server to create Flutter project
# Ask the AI: "Create a new Flutter project using the create_project tool"

# Navigate to your new project
cd my_saas_app

# Copy template files (pubspec.yaml, analysis_options.yaml, etc.)
# Install dependencies from pubspec.yaml
flutter pub get

# Configure Firebase
dart pub global activate flutterfire_cli
flutterfire configure
```

## Features

- **Streaming Authentication** - Real-time auth state updates
- **Riverpod State Management** - With code generation for clean providers
- **Firebase Integration** - Auth, Firestore with streaming patterns
- **Go Router Navigation** - Declarative routing
- **AI-Assisted Development** - Optimized for GitHub Copilot

## Getting Started

1. Enable the Dart MCP server in VS Code settings
2. Copy the `pubspec.yaml` dependencies to your project
3. Run `flutter pub get` to install dependencies
4. Configure Firebase using FlutterFire CLI
5. Follow the architectural patterns in `.github/copilot-instructions.md`

This template prioritizes real-time streaming data, clean state management with Riverpod, and AI-assisted development.
