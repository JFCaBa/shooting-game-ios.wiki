# Location Services

## Overview
Location services are critical for:
- Player positioning
- Shot accuracy
- Hit detection
- Map visualization

## Core Location Integration

### Setup
```swift
let locationManager = CLLocationManager()
locationManager.desiredAccuracy = kCLLocationAccuracyBest
locationManager.startUpdatingLocation()
locationManager.startUpdatingHeading()
```

### Permissions
Required permissions in Info.plist:
- NSLocationWhenInUseUsageDescription
- NSLocationAlwaysAndWhenInUseUsageDescription

## Location Calculations

### Bearing Calculation
```swift
extension CLLocation {
    func bearing(to destination: CLLocation) -> Double
}
```

### Distance Calculation
Uses CLLocation's built-in distance calculation:
```swift
let distance = currentLocation.distance(from: targetLocation)
```

## Map Integration
- MKMapView for player visualization
- Custom annotations for players
- Real-time location updates