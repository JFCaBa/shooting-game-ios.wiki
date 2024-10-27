# Services

## GameManager
Core game service managing game logic and player interactions.

### Responsibilities
- Game session management
- Shooting mechanics
- Hit detection
- Player synchronization

### Key Methods
```swift
func startGame()
func shoot(location: LocationData, heading: Double)
func endGame()
```

## WebSocketService
Handles real-time communication with game server.

### Features
- Connection management
- Message encoding/decoding
- Realtime updates

### Protocol
```swift
protocol WebSocketServiceDelegate: AnyObject {
    func webSocketDidConnect()
    func webSocketDidDisconnect(error: Error?)
    func webSocketDidReceiveMessage(_ message: GameMessage)
}
```

## PlayerManagerService
Manages player state and persistence.

### Features
- Player updates
- Stale player cleanup
- Data synchronization

### Key Operations
```swift
func updatePlayer(_ player: Player)
func startHeartbeat()
func stopHeartbeat()
```

## CoreDataManager
Handles data persistence using CoreData.

### Operations
- CRUD operations
- Context management
- Entity mapping

### Key Methods
```swift
func createOrUpdatePlayer(from player: Player)
func getStoredPlayers() -> [Player]
func deletePlayer(id: String)
```