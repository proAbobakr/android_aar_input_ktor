# Car Selling SDK

An Android AAR library for integrating car selling functionality into super apps. Built with MVI architecture, Jetpack Compose Material 3, and Ktor networking.

## Features

- **MVI Architecture**: Clean, reactive architecture for predictable state management
- **Material 3 Design**: Modern UI with blue color scheme and automatic dark/light theme support
- **Ktor Networking**: Robust HTTP client for API communication
- **Three-Step Form Flow**:
  1. **Specifications**: Car make, model, year, mileage, condition (multi-choice), transmission (dropdown)
  2. **Pricing & Parts**: Price range inputs and dynamic car parts list management
  3. **Confirmation**: Summary view with server submission

## Integration

### 1. Add Dependency

Add the AAR to your app's `libs` folder and include it in your `build.gradle`:

```kotlin
dependencies {
    implementation files('libs/car-selling-sdk.aar')
    
    // Required dependencies (if not already in your app)
    implementation "androidx.compose:compose-bom:2024.02.00"
    implementation "androidx.compose.ui:ui"
    implementation "androidx.compose.material3:material3"
    implementation "androidx.navigation:navigation-compose:2.7.6"
    implementation "io.ktor:ktor-client-core:2.3.7"
    implementation "io.ktor:ktor-client-android:2.3.7"
}
```

### 2. Initialize SDK

Initialize the SDK with your API base URL in your Application class:

```kotlin
import com.superapp.carselling.CarSellingSDK

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        CarSellingSDK.initialize("https://api.yourapp.com")
    }
}
```

### 3. Use in Compose

Integrate the car selling flow in your Compose UI:

```kotlin
import com.superapp.carselling.CarSellingSDK
import com.superapp.carselling.data.CarListing

@Composable
fun MyScreen() {
    CarSellingSDK.CarSellingFlow(
        onComplete = { carListing: CarListing ->
            // Handle successful submission
            Log.d("CarSelling", "Car listing submitted: ${carListing.specifications.make} ${carListing.specifications.model}")
        },
        onError = { error ->
            // Handle errors (optional)
            Log.e("CarSelling", "Error: $error")
        },
        darkTheme = null // Uses system theme, or specify true/false
    )
}
```

## API Endpoint

The SDK expects a POST endpoint at `/api/car-listings` that accepts the following JSON structure:

```json
{
  "specifications": {
    "make": "Toyota",
    "model": "Camry",
    "year": 2020,
    "mileage": "50000",
    "condition": "GOOD",
    "transmission": "AUTOMATIC"
  },
  "pricing": {
    "minPrice": 20000.0,
    "maxPrice": 25000.0
  },
  "parts": [
    {
      "name": "Front Bumper",
      "condition": "Excellent",
      "price": 500.0
    }
  ]
}
```

## Data Models

### CarListing
- `specifications: CarSpecifications` - Car details
- `pricing: CarPricing` - Price range
- `parts: List<CarPart>` - List of car parts

### CarSpecifications
- `make: String` - Car manufacturer
- `model: String` - Car model
- `year: Int` - Manufacturing year
- `mileage: String` - Current mileage
- `condition: CarCondition` - Overall condition (EXCELLENT, GOOD, FAIR, POOR)
- `transmission: TransmissionType` - Transmission type (MANUAL, AUTOMATIC, CVT)

### CarPricing
- `minPrice: Double` - Minimum selling price
- `maxPrice: Double` - Maximum selling price

### CarPart
- `name: String` - Part name
- `condition: String` - Part condition
- `price: Double` - Part price

## Theme Customization

The SDK uses a blue-based Material 3 theme that automatically adapts to light and dark modes. The theme integrates seamlessly with most super app designs while maintaining its own visual identity.

## Network Configuration

The SDK uses Ktor with the following default configuration:
- JSON serialization with kotlinx.serialization
- Request/response logging in debug builds
- Android engine for optimal performance
- Automatic retry logic for network failures

## Requirements

- Android API 24+ (Android 7.0)
- Kotlin 1.9+
- Compose BOM 2024.02.00+

## Architecture

The SDK follows clean architecture principles:

```
┌─ UI Layer (Compose) ─────────────┐
│  ├─ Screens (Specification,      │
│  │   Pricing, Confirmation)      │
│  ├─ ViewModels (MVI)             │
│  └─ Navigation                   │
├─ Domain Layer ───────────────────┤
│  ├─ Data Models                  │
│  └─ Repository                   │
├─ Data Layer ─────────────────────┤
│  ├─ Network (Ktor)               │
│  └─ API Service                  │
└───────────────────────────────────┘
```

## License

This library is proprietary software. See license terms for usage rights.