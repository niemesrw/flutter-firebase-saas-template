# GitHub Copilot Instructions for Flutter/Firebase SaaS Template

## Project Overview
This is a Flutter/Firebase SaaS template using streaming authentication and real-time data patterns with Riverpod state management.

## Project Initialization
```bash
# Create Flutter project from this template
flutter create my_saas_app
cd my_saas_app

# Install dependencies (already defined in pubspec.yaml)
flutter pub get

# Configure Firebase
dart pub global activate flutterfire_cli
flutterfire configure
```

## Core Architecture

### State Management with Riverpod
Always use Riverpod with code generation:

```dart
@riverpod
class AuthNotifier extends _$AuthNotifier {
  @override
  Stream<User?> build() {
    return FirebaseAuth.instance.authStateChanges();
  }
}
```

### Streaming Authentication Pattern
Use Firebase auth streams for real-time authentication state:

```dart
@riverpod
Stream<User?> authState(AuthStateRef ref) {
  return FirebaseAuth.instance.authStateChanges();
}

// UI automatically updates with auth changes
class AuthGate extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authState = ref.watch(authStateProvider);
    
    return authState.when(
      data: (user) => user != null ? DashboardPage() : LoginPage(),
      loading: () => LoadingScreen(),
      error: (error, _) => ErrorScreen(error: error),
    );
  }
}
```

### Firestore Streaming Pattern
Default to streams for all Firestore operations:

```dart
@riverpod
Stream<List<Document>> documents(DocumentsRef ref) {
  final user = ref.watch(authStateProvider).value;
  if (user == null) return Stream.value([]);
  
  return FirebaseFirestore.instance
      .collection('documents')
      .where('userId', isEqualTo: user.uid)
      .snapshots()
      .map((snapshot) => snapshot.docs
          .map((doc) => Document.fromJson(doc.data()))
          .toList());
}
```

## SaaS-Specific Patterns

### Multi-Tenant Organization Access
Stream organization membership and permissions for team-based SaaS:

```dart
@riverpod
Stream<List<Organization>> userOrganizations(UserOrganizationsRef ref) {
  // Stream organizations user belongs to
}

@riverpod  
Stream<UserPermissions> userPermissions(UserPermissionsRef ref) {
  // Stream real-time permissions for current org context
}
```

### Subscription & Billing Streams
Always stream subscription status and usage for SaaS apps:

```dart
@riverpod
Stream<SubscriptionStatus> subscriptionStatus(SubscriptionStatusRef ref) {
  // Stream Stripe subscription status from Firestore
}

@riverpod
Stream<UsageMetrics> usageMetrics(UsageMetricsRef ref) {
  // Stream real-time usage data for billing/limits
}
```

### Firebase Functions Integration
Use Firebase Functions for SaaS backend logic:
- User provisioning on signup
- Stripe webhook handling  
- Email notifications
- Usage tracking and aggregation
- Organization management

### Security & Access Control
Implement proper Firestore security rules for multi-tenant access:
- Users can only access their own data
- Organization-based access control
- Role-based permissions within organizations

## Development Guidelines

### Key Patterns
1. **Always use streams** for Firebase data (auth, Firestore)
2. **Use Riverpod code generation** with `@riverpod` annotation
3. **ConsumerWidget** for all widgets that read providers
4. **AsyncValue.guard()** for error handling in async operations
5. **Accessibility-first design** - Include semantic labels, proper contrast, keyboard navigation

### Accessibility Guidelines
Always implement proper accessibility in UI components:
- Use `Semantics` widgets for screen reader support
- Provide meaningful labels with `semanticsLabel`
- Ensure sufficient color contrast (4.5:1 minimum)
- Support keyboard navigation and focus management
- Test with TalkBack/VoiceOver enabled
- Use `MaterialApp.builder` for consistent accessibility theming

### Project Setup
Use the Dart MCP server to initialize project structure and create files:
- Ask the AI to "create a new Flutter project with Riverpod providers"
- The Dart MCP server will use the `create_project` tool to set up appropriate folder structure
- Follow streaming patterns for all data providers

### Development Workflow
**Always use Context7 MCP** to look up recent documentation before beginning development:
- Use Context7 to get latest Flutter, Firebase, and Riverpod documentation
- Check for updated patterns and best practices before implementing features

**Use Dart MCP server** for all development tasks it supports:
- `run_tests` for running unit, widget, and integration tests
- `hot_reload` for applying code changes to running Flutter apps
- `create_project` for setting up new Flutter/Dart projects
- Use Dart MCP server instead of terminal commands when available

**Use Maestro MCP server** for UX testing and app automation:
- Create Maestro flows for testing user journeys and UI interactions
- Test authentication flows, navigation, and key SaaS features
- Automate regression testing of critical user paths
- Validate accessibility and user experience across devices

### Code Generation
Run after adding new providers:
```bash
dart run build_runner build
```

This template prioritizes real-time streaming data, clean state management with Riverpod, and AI-assisted development through the Dart MCP server.
