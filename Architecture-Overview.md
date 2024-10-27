# Architecture Overview

ShootingApp follows the MVVM-C (Model-View-ViewModel-Coordinator) architecture pattern with clean separation of concerns.

## Core Components

### Models
- `Player`: Represents player data
- `LocationData`: Encapsulates location information
- `GameMessage`: WebSocket communication structure

### ViewModels
- `HomeViewModel`: Manages game state and player actions
- `MapViewModel`: Handles map-related logic and player tracking

### Views
- `HomeViewController`: Main game interface
- `MapViewController`: Player location visualization
- `StatusBarView`: Custom UI component for stats

### Coordinators
- `AppCoordinator`: Main navigation flow
- `CoordinatorProtocol`: Base coordinator contract

## Data Flow
1. User interactions trigger view events
2. ViewModels process these events
3. Models update through services
4. ViewModels observe model changes
5. Views react to ViewModel updates

## Services
- `GameManager`: Core game logic
- `WebSocketService`: Real-time communication
- `PlayerManagerService`: Player state management
- `CoreDataManager`: Data persistence