# Project Structure

The project is organized into the following main directories:

## App
- `AppDelegate.swift`
- `SceneDelegate.swift`
- `AppCoordinator.swift`

## Features
### Home
- `HomeViewController.swift`
- `HomeViewModel.swift`
- `StatusBarView.swift`

### Map
- `MapViewController.swift`
- `MapViewModel.swift`
- `PlayerAnnotationView.swift`

## Models
- `Player.swift`
- `LocationData.swift`
- `GameMessage.swift`

## Services
- `GameManager.swift`
- `WebSocketService.swift`
- `PlayerManagerService.swift`
- `CoreDataManager.swift`

## Extensions
- `CLLocation+Bearing.swift`
- `Double+DegreesToRadians.swift`
- `Notification+Names.swift`

## CoreData
- `PlayerEntity+CoreDataClass.swift`
- `PlayerEntity+CoreDataProperties.swift`

## Tests
- `ShootingAppTests/`
- `ShootingAppUITests/`