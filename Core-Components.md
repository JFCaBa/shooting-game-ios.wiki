# Core Components

## Models

### Player
```swift
struct Player: Codable {
    let id: String
    let location: LocationData
    let heading: Double
    let timestamp: Date
}
```
Represents a player in the game with their location and orientation.

### LocationData
```swift
struct LocationData: Codable {
    let latitude: Double
    let longitude: Double
    let altitude: Double
    let accuracy: Double
}
```
Encapsulates location information for players and game objects.

### GameMessage
```swift
struct GameMessage: Codable {
    enum MessageType: String, Codable {
        case join
        case shoot
        case hit
        case leave
    }
    let type: MessageType
    let playerId: String
    let data: MessageData
    let timestamp: Date
}
```
Network communication structure for game events.

## Services

### GameManager
Singleton service managing core game logic:
- Player shooting mechanics
- Hit detection
- Game session management

### WebSocketService
Handles real-time communication:
- Server connection
- Message sending/receiving
- Connection state management

### PlayerManagerService
Manages player states:
- Player updates
- Stale player cleanup
- Player persistence

### CoreDataManager
Handles data persistence:
- Player data storage
- CRUD operations
- Context management

## UI Components

### StatusBarView
Custom view displaying:
- Ammunition count
- Health points
- Visual feedback

### PlayerAnnotationView
Custom map annotation for:
- Player positions
- Heading indicators
- Player status