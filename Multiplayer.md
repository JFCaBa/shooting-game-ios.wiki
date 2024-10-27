# Multiplayer

## WebSocket Communication

### Message Types
- join: New player connection
- shoot: Player shot fired
- hit: Player hit confirmed
- leave: Player disconnection

### Message Format
```json
{
    "type": "messageType",
    "playerId": "uniqueId",
    "data": {
        "player": {
            "location": {
                "latitude": 0.0,
                "longitude": 0.0,
                "altitude": 0.0,
                "accuracy": 0.0
            },
            "heading": 0.0
        },
        "shotId": "uniqueShotId",
        "hitPlayerId": "targetPlayerId"
    },
    "timestamp": "ISO8601Date"
}
```

## Player Synchronization

### State Management
- Real-time position updates
- Heading synchronization
- Player status broadcast

### Cleanup
- Stale player removal
- Connection monitoring
- Error handling