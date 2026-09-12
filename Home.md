# PreFlight (NetGuard)

A network security monitoring dashboard built for the WeThinkCode Mobile Development elective (Track 1: Flutter + Dart fundamentals).

## The Problem

Small teams, home networks, and student projects rarely have visibility into their own network security posture. Enterprise SOC tools are expensive and complex. PreFlight demonstrates the core idea of one at a lightweight, approachable scale: know what's open, what's closed, and what's being actively monitored, at a glance.

## Features

- Defense Dashboard - at-a-glance metrics (active scans, node count, uptime)
- NetGuard Logs - a live, sortable, searchable table of port-scan results
- Real-time Scanning - toggle simulated live monitoring on and off; new results stream in automatically via a background timer
- Persistence - scan history and scanning state survive a page refresh (local storage)
- Clear Local Cache - reset scan history with a confirmation step
- Dark and light theme toggle
- Responsive layout - NavigationRail on desktop, Drawer menu on mobile

## Tech Stack

- Flutter (web target, Chrome)
- Dart
- State management: StatefulWidget with state lifted to DashboardShell (a deliberate fundamentals-first choice over an external package)
- shared_preferences for local persistence
- Timer.periodic for simulated live scanning

## Architecture

The main entry point is lib/main.dart, which sets up the app theme and root widget.

All screens live under lib/src/screens/:
- dashboard_shell.dart handles navigation and holds the shared state (logs, scanning status, theme)
- defense_dashboard_screen.dart shows the metrics overview
- netguard_logs_screen.dart shows the sortable and searchable log table
- settings_screen.dart handles preferences, the scanning toggle, and cache clearing

State flows one way: DashboardShell owns the source of truth for logs and scanning status, and passes data plus callback functions down to the child screens. This is a hands-on demonstration of Flutter's "lifting state up" pattern, used deliberately instead of reaching for a state management package before it's actually needed.

## Running Locally

Clone the repo, then run:

    flutter pub get
    flutter run -d chrome

## See Also

[[Development-Log]] - day-by-day build notes
