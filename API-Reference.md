# API Reference

This documentation provides a complete reference for the IWS (INMET Weather Stations) package API.

## Installation

```bash
pip install iws
```

## Quick Start

```python
from iws import InmetStations, GeoCoordinates, get_climate_data

# Initialize station manager
stations = InmetStations()

# Find nearest station to São Paulo
sao_paulo = GeoCoordinates(-23.55052, -46.633308)
nearest = stations.find_nearest(sao_paulo, only_automatic=True)

# Get climate data
data = get_climate_data(nearest[0], "2023-01-01", "2023-01-31")
print(data.head())
```

## Main Modules

### Core Imports

```python
from iws import (
    InmetStations,        # Station management
    InmetStation,         # Individual station model
    GeoCoordinates,       # Geographic coordinates
    Distance,             # Distance with units
    get_climate_data,     # Climate data retrieval
)
```

### Type Definitions

```python
from iws.types import (
    DateType,             # Date type (str | pd.Timestamp)
    DistanceUnit,         # Distance units (cm, m, km, mi)
    TimeAggregation,      # Time aggregation (hourly, daily, monthly)
)
```

### Exception Handling

```python
from iws.exceptions import (
    InvalidUnitError,     # Invalid distance unit
    InvalidLatitudeError, # Invalid latitude value
    InvalidLongitudeError # Invalid longitude value
)
```

---

## Classes

### InmetStations

Main class for managing and searching INMET weather stations.

#### Constructor

```python
InmetStations(update: bool = True)
```

**Parameters:**
- `update` (bool, optional): Update station data from API on initialization. Default: `True`.

**Note:** Station data is cached locally for improved performance.

#### Methods

##### `list()`

Returns all available weather stations.

```python
def list() -> List[InmetStation]
```

**Returns:**
- `List[InmetStation]`: Complete list of weather stations.

**Example:**
```python
stations = InmetStations()
all_stations = stations.list()
print(f"Total stations: {len(all_stations)}")

# Filter operating stations
operating = [s for s in all_stations if s.is_operating]
print(f"Operating stations: {len(operating)}")
```

##### `find_nearest()`

Finds the nearest weather stations to a specific location.

```python
def find_nearest(
    location: GeoCoordinates,
    n_nearest: int = 1,
    only_operating: bool = True,
    only_automatic: bool = False
) -> List[InmetStation]
```

**Parameters:**
- `location` (GeoCoordinates): Target geographic location
- `n_nearest` (int, optional): Number of stations to return. Default: `1`
- `only_operating` (bool, optional): Include only active stations. Default: `True`
- `only_automatic` (bool, optional): Include only automatic stations. Default: `False`

**Returns:**
- `List[InmetStation]`: List of nearest stations, sorted by distance.

**Example:**
```python
coords = GeoCoordinates(-23.55052, -46.633308)  # São Paulo
nearest = stations.find_nearest(coords, n_nearest=3, only_automatic=True)

for i, station in enumerate(nearest, 1):
    distance = station.distance_to(coords)
    print(f"{i}. {station.name} - {distance}")
```

##### `find_around()`

Finds weather stations within a specified radius.

```python
def find_around(
    location: GeoCoordinates,
    maximum_distance: Distance = Distance(100.0, "km"),
    only_operating: bool = True
) -> List[InmetStation]
```

**Parameters:**
- `location` (GeoCoordinates): Center point for search
- `maximum_distance` (Distance, optional): Search radius. Default: `100 km`
- `only_operating` (bool, optional): Include only active stations. Default: `True`

**Returns:**
- `List[InmetStation]`: Stations within the specified radius.

**Example:**
```python
coords = GeoCoordinates(-23.55052, -46.633308)
nearby = stations.find_around(coords, Distance(50, "km"))
print(f"Found {len(nearby)} stations within 50km")

# Group by state
from collections import defaultdict
by_state = defaultdict(list)
for station in nearby:
    state = station.name.split('/')[-1].strip()
    by_state[state].append(station)

for state, stations_list in by_state.items():
    print(f"{state}: {len(stations_list)} stations")
```

##### `__getitem__()`

Retrieves a station by its code.

```python
def __getitem__(station_code: str) -> InmetStation
```

**Parameters:**
- `station_code` (str): Unique station identifier

**Returns:**
- `InmetStation`: Station with the specified code

**Raises:**
- `KeyError`: If station code doesn't exist

**Example:**
```python
try:
    station = stations["A001"]
    print(f"Station: {station.name}")
    print(f"Type: {station.type_of_operation}")
except KeyError:
    print("Station not found")
```

---

### InmetStation

Represents an individual INMET weather station.

#### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | `str` | Station name and location |
| `station_code` | `str` | Unique station identifier |
| `coordinates` | `GeoCoordinates` | Geographic position |
| `altitude` | `float` | Elevation in meters |
| `is_operating` | `bool` | Current operational status |
| `operate_since` | `str` | Start date of operation |
| `operated_until` | `str` | End date (if discontinued) |
| `type_of_operation` | `Literal["Automatic", "Traditional"]` | Type of data collection method |

#### Methods

##### `distance_to()`

Calculates distance to another location.

```python
def distance_to(other: Union[InmetStation, GeoCoordinates]) -> Distance
```

**Parameters:**
- `other` (InmetStation | GeoCoordinates): Target location

**Returns:**
- `Distance`: Distance between locations

**Raises:**
- `TypeError`: If `other` is not a valid type

**Example:**
```python
station1 = stations["A001"]
station2 = stations["A002"]
coords = GeoCoordinates(-23.55, -46.63)

# Distance between stations
dist_stations = station1.distance_to(station2)
print(f"Station distance: {dist_stations}")

# Distance to coordinates
dist_coords = station1.distance_to(coords)
print(f"Distance to coords: {dist_coords.transform_to('m')}")
```

---

### GeoCoordinates

Represents geographic coordinates with validation.

#### Constructor

```python
GeoCoordinates(latitude: float, longitude: float)
```

**Parameters:**
- `latitude` (float): Latitude in decimal degrees (-90 to 90)
- `longitude` (float): Longitude in decimal degrees (-180 to 180)

**Raises:**
- `InvalidLatitudeError`: If latitude is out of valid range
- `InvalidLongitudeError`: If longitude is out of valid range

#### Attributes

- `latitude` (Latitude): Validated latitude coordinate
- `longitude` (Longitude): Validated longitude coordinate

#### Methods

##### `distance_to()`

Calculates distance using the Haversine formula.

```python
def distance_to(other: GeoCoordinates) -> Distance
```

**Parameters:**
- `other` (GeoCoordinates): Destination coordinates

**Returns:**
- `Distance`: Great-circle distance in kilometers

**Example:**
```python
# Major Brazilian cities
sao_paulo = GeoCoordinates(-23.55052, -46.633308)
rio_janeiro = GeoCoordinates(-22.906847, -43.172896)
brasilia = GeoCoordinates(-15.7942287, -47.8821658)

# Calculate distances
sp_rj = sao_paulo.distance_to(rio_janeiro)
sp_bsb = sao_paulo.distance_to(brasilia)

print(f"São Paulo → Rio: {sp_rj}")
print(f"São Paulo → Brasília: {sp_bsb}")
```

##### `to_point()`

Converts to Shapely Point for geospatial operations.

```python
def to_point() -> Point
```

**Returns:**
- `Point`: Shapely Point object

**Example:**
```python
from shapely.geometry import Polygon

coords = GeoCoordinates(-23.55052, -46.633308)
point = coords.to_point()

# Check if point is within a polygon
area = Polygon([(-24, -47), (-24, -46), (-23, -46), (-23, -47)])
is_inside = area.contains(point)
print(f"Point inside area: {is_inside}")
```

---

### Distance

Represents distance values with unit conversion capabilities.

#### Constructor

```python
Distance(distance: float, unit: DistanceUnit)
```

**Parameters:**
- `distance` (float): Numeric distance value
- `unit` (DistanceUnit): Unit of measurement ("cm", "m", "km", "mi")

**Raises:**
- `InvalidUnitError`: If unit is not supported

#### Attributes

- `distance` (float): Numeric value
- `unit` (DistanceUnit): Current unit

#### Methods

##### `transform_to()`

Converts distance to a different unit.

```python
def transform_to(unit: DistanceUnit) -> Distance
```

**Parameters:**
- `unit` (DistanceUnit): Target unit for conversion

**Returns:**
- `Distance`: New Distance object with converted value

**Raises:**
- `InvalidUnitError`: If target unit is invalid

**Conversion Factors:**
- 1 km = 1000 m = 100,000 cm ≈ 0.621371 mi
- 1 mi ≈ 1.609344 km

**Example:**
```python
# Different representations of the same distance
distance_km = Distance(1.5, "km")
distance_m = distance_km.transform_to("m")
distance_mi = distance_km.transform_to("mi")

print(f"{distance_km}")      # 1.50 km
print(f"{distance_m}")       # 1500.00 m
print(f"{distance_mi}")      # 0.93 mi

# Chain conversions
distance_cm = distance_km.transform_to("m").transform_to("cm")
print(f"{distance_cm}")      # 150000.00 cm
```

---

## Functions

### get_climate_data()

Retrieves historical climate data for automatic weather stations.

```python
def get_climate_data(
    station: InmetStation,
    start_date: DateType,
    end_date: DateType,
    update_data_list: bool = False
) -> pd.DataFrame
```

**Parameters:**
- `station` (InmetStation): Target weather station
- `start_date` (DateType): Start date (ISO format string or pandas Timestamp)
- `end_date` (DateType): End date (ISO format string or pandas Timestamp)
- `update_data_list` (bool, optional): Refresh INMET data catalog. Default: `False`

**Returns:**
- `pd.DataFrame`: Time series data with datetime index (UTC-3 timezone)

**Raises:**
- `ConnectionError`: If INMET data catalog cannot be loaded
- `ValueError`: If station is not automatic (only automatic stations provide data)

#### DataFrame Structure

**Index:**
- `datetime`: Timestamp in UTC-3 timezone

**Columns:**

| Column | Description | Typical Unit |
|--------|-------------|--------------|
| `precipitation` | Precipitation amount | mm |
| `pressure` | Atmospheric pressure | hPa |
| `pressure_max` | Maximum pressure | hPa |
| `pressure_min` | Minimum pressure | hPa |
| `radiation` | Solar radiation | kJ/m² |
| `air_temperature` | Air temperature | °C |
| `dew_point` | Dew point temperature | °C |
| `air_temperature_max` | Maximum air temperature | °C |
| `air_temperature_min` | Minimum air temperature | °C |
| `dew_point_max` | Maximum dew point | °C |
| `dew_point_min` | Minimum dew point | °C |
| `relative_humidity` | Relative humidity | % |
| `relative_humidity_max` | Maximum relative humidity | % |
| `relative_humidity_min` | Minimum relative humidity | % |
| `wind_direction` | Wind direction | degrees |
| `wind_gust` | Wind gust speed | m/s |
| `wind_speed` | Wind speed | m/s |

**Attributes:**
- `attrs["units"]`: Dictionary mapping column names to their units

#### Usage Examples

**Basic Usage:**
```python
stations = InmetStations()
station = stations.find_nearest(
    GeoCoordinates(-23.55052, -46.633308),
    only_automatic=True
)[0]

# Get one month of data
data = get_climate_data(station, "2023-06-01", "2023-06-30")
print(f"Data shape: {data.shape}")
print(f"Date range: {data.index.min()} to {data.index.max()}")
print(f"Units: {data.attrs['units']}")
```

**Data Analysis:**
```python
# Monthly statistics
monthly_stats = data.resample('M').agg({
    'air_temperature': ['mean', 'min', 'max'],
    'precipitation': 'sum',
    'relative_humidity': 'mean',
    'wind_speed': 'mean'
})

print("Monthly Climate Summary:")
print(monthly_stats)

# Daily temperature range
data['temp_range'] = data['air_temperature_max'] - data['air_temperature_min']
daily_range = data.resample('D')['temp_range'].mean()

print(f"Average daily temperature range: {daily_range.mean():.1f}°C")
```

**Handling Missing Data:**
```python
# Check data completeness
completeness = (1 - data.isnull().sum() / len(data)) * 100
print("Data completeness by variable:")
for col, pct in completeness.items():
    print(f"  {col}: {pct:.1f}%")

# Fill missing temperature data with interpolation
data_filled = data.copy()
data_filled['air_temperature'] = data_filled['air_temperature'].interpolate()

# Remove days with excessive missing data
daily_complete = data.resample('D').count()
good_days = daily_complete[daily_complete['air_temperature'] >= 20].index
data_quality = data[data.index.date.isin(good_days.date)]
```

---

## Type Definitions

### DateType

```python
DateType = Union[str, pd.Timestamp]
```

Flexible date input type supporting:
- **ISO date strings**: "2023-01-01", "2023-12-31"
- **Pandas Timestamps**: `pd.Timestamp("2023-01-01")`

### DistanceUnit

```python
DistanceUnit = Literal["cm", "m", "km", "mi"]
```

Supported distance units:
- `"cm"`: Centimeters
- `"m"`: Meters
- `"km"`: Kilometers
- `"mi"`: Miles (statute miles)

### TimeAggregation

```python
TimeAggregation = Literal["hourly", "daily", "monthly"]
```

Time aggregation levels for future functionality:
- `"hourly"`: Hour-by-hour data
- `"daily"`: Daily aggregated data
- `"monthly"`: Monthly aggregated data

*Note: Currently not used in any functions.*

---

## Exception Handling

### InvalidUnitError

Raised when an unsupported distance unit is specified.

```python
try:
    invalid_distance = Distance(100, "yards")  # Unsupported unit
except InvalidUnitError as e:
    print(f"Unit error: {e}")
```

### InvalidLatitudeError

Raised when latitude is outside the valid range (-90° to 90°).

```python
try:
    invalid_coords = GeoCoordinates(95.0, -46.63)  # Latitude > 90°
except InvalidLatitudeError as e:
    print(f"Latitude error: {e}")
```

### InvalidLongitudeError

Raised when longitude is outside the valid range (-180° to 180°).

```python
try:
    invalid_coords = GeoCoordinates(-23.55, 185.0)  # Longitude > 180°
except InvalidLongitudeError as e:
    print(f"Longitude error: {e}")
```

---

## Complete Usage Examples

### Example 1: Regional Climate Analysis

```python
from iws import InmetStations, GeoCoordinates, Distance, get_climate_data
import pandas as pd
import matplotlib.pyplot as plt

# Initialize station manager
stations = InmetStations()

# Define region center (Brasília)
center = GeoCoordinates(-15.7942287, -47.8821658)

# Find stations in the region
regional_stations = stations.find_around(
    location=center,
    maximum_distance=Distance(200, "km"),
    only_operating=True
)

print(f"Found {len(regional_stations)} stations within 200km of Brasília")

# Filter automatic stations for data collection
auto_stations = [s for s in regional_stations if s.type_of_operation == "Automatic"]
print(f"Automatic stations: {len(auto_stations)}")

# Collect climate data
climate_data = {}
for station in auto_stations[:5]:  # Limit to first 5 for demo
    try:
        data = get_climate_data(station, "2023-01-01", "2023-03-31")
        if len(data) > 100:  # Only use stations with sufficient data
            climate_data[station.station_code] = {
                'name': station.name,
                'data': data,
                'distance': station.distance_to(center)
            }
            print(f"✓ {station.name}: {len(data)} records")
    except Exception as e:
        print(f"✗ {station.name}: {e}")

# Compare temperature patterns
plt.figure(figsize=(12, 6))
for code, info in climate_data.items():
    daily_temp = info['data']['air_temperature'].resample('D').mean()
    plt.plot(daily_temp.index, daily_temp.values,
             label=f"{info['name']} ({info['distance']})")

plt.title("Daily Average Temperature Comparison")
plt.xlabel("Date")
plt.ylabel("Temperature (°C)")
plt.legend()
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()
```

### Example 2: Station Network Coverage Analysis

```python
from iws import InmetStations, GeoCoordinates, Distance
import numpy as np
import matplotlib.pyplot as plt

stations = InmetStations()

# Define analysis grid over Brazil
lat_range = np.arange(-35, 5, 1)  # South to North
lon_range = np.arange(-75, -30, 1)  # West to East

coverage_data = []

for lat in lat_range:
    for lon in lon_range:
        try:
            point = GeoCoordinates(lat, lon)

            # Find nearest operating station
            nearest = stations.find_nearest(
                point,
                n_nearest=1,
                only_operating=True
            )

            if nearest:
                distance = nearest[0].distance_to(point)
                coverage_data.append({
                    'lat': lat,
                    'lon': lon,
                    'nearest_distance': distance.distance,
                    'station_type': nearest[0].type_of_operation
                })
        except:
            continue

# Convert to DataFrame for analysis
coverage_df = pd.DataFrame(coverage_data)

print("Station Network Coverage Analysis:")
print(f"Average distance to nearest station: {coverage_df['nearest_distance'].mean():.1f} km")
print(f"Maximum distance to nearest station: {coverage_df['nearest_distance'].max():.1f} km")

# Coverage quality zones
coverage_df['coverage_quality'] = pd.cut(
    coverage_df['nearest_distance'],
    bins=[0, 50, 100, 200, float('inf')],
    labels=['Excellent', 'Good', 'Fair', 'Poor']
)

print("\nCoverage Quality Distribution:")
print(coverage_df['coverage_quality'].value_counts())
```

### Example 3: Climate Data Quality Assessment

```python
from iws import InmetStations, GeoCoordinates, get_climate_data
import pandas as pd

stations = InmetStations()

# Select a station for quality analysis
station = stations.find_nearest(
    GeoCoordinates(-23.55052, -46.633308),
    only_automatic=True
)[0]

print(f"Analyzing data quality for: {station.name}")

# Get one year of data
data = get_climate_data(station, "2023-01-01", "2023-12-31")

def assess_data_quality(df):
    """Comprehensive data quality assessment"""

    quality_report = {}

    # Missing data analysis
    missing_pct = (df.isnull().sum() / len(df)) * 100
    quality_report['missing_data'] = missing_pct.to_dict()

    # Temporal coverage
    expected_hours = pd.date_range(
        start=df.index.min().normalize(),
        end=df.index.max().normalize() + pd.Timedelta(days=1),
        freq='H'
    )[:-1]  # Remove last hour to avoid overlap

    coverage_pct = (len(df) / len(expected_hours)) * 100
    quality_report['temporal_coverage'] = coverage_pct

    # Outlier detection (simple Z-score method)
    outliers = {}
    numeric_cols = df.select_dtypes(include=[np.number]).columns

    for col in numeric_cols:
        if col in df.columns and not df[col].isnull().all():
            z_scores = np.abs((df[col] - df[col].mean()) / df[col].std())
            outlier_count = (z_scores > 3).sum()
            outliers[col] = outlier_count

    quality_report['outliers'] = outliers

    # Data gaps (consecutive missing periods)
    gaps = []
    for col in ['air_temperature', 'precipitation', 'relative_humidity']:
        if col in df.columns:
            null_groups = df[col].isnull().astype(int).groupby(
                df[col].notnull().astype(int).cumsum()
            ).sum()
            max_gap = null_groups.max() if len(null_groups) > 0 else 0
            gaps.append((col, max_gap))

    quality_report['max_gaps'] = dict(gaps)

    return quality_report

# Perform quality assessment
quality = assess_data_quality(data)

print("\n" + "="*50)
print("DATA QUALITY REPORT")
print("="*50)

print(f"\nTemporal Coverage: {quality['temporal_coverage']:.1f}%")

print(f"\nMissing Data by Variable:")
for var, pct in quality['missing_data'].items():
    if pct > 0:
        status = "⚠️" if pct > 10 else "ℹ️"
        print(f"  {status} {var}: {pct:.1f}%")

print(f"\nOutliers Detected:")
for var, count in quality['outliers'].items():
    if count > 0:
        print(f"  • {var}: {count} outliers")

print(f"\nMaximum Consecutive Missing Hours:")
for var, gap in quality['max_gaps'].items():
    if gap > 0:
        print(f"  • {var}: {gap} hours")

# Generate monthly data availability heatmap
monthly_availability = data.resample('M').count()
monthly_expected = data.resample('M').size()
availability_pct = (monthly_availability / monthly_expected.values.reshape(-1, 1)) * 100

print(f"\nMonthly Data Availability (%):")
print(availability_pct[['air_temperature', 'precipitation', 'relative_humidity']].round(1))
```

---

## Best Practices

### 1. Station Selection
- **Always prefer automatic stations** for data retrieval
- **Filter by operational status** when searching for stations
- **Consider station distance** vs. data availability trade-offs

```python
# Good practice: comprehensive station filtering
def find_best_station(location, max_distance_km=100):
    stations = InmetStations()

    candidates = stations.find_around(
        location,
        Distance(max_distance_km, "km"),
        only_operating=True
    )

    # Prefer automatic stations
    auto_stations = [s for s in candidates if s.type_of_operation == "Automatic"]

    if auto_stations:
        return auto_stations[0]  # Closest automatic station
    elif candidates:
        print("Warning: No automatic stations found, using traditional station")
        return candidates[0]
    else:
        raise ValueError(f"No stations found within {max_distance_km}km")
```

### 2. Data Retrieval
- **Limit date ranges** for large datasets to avoid timeouts
- **Handle missing data appropriately** for your analysis
- **Validate data quality** before analysis

```python
# Good practice: robust data retrieval
def get_quality_data(station, start_date, end_date, min_completeness=0.8):
    """Get climate data with quality validation"""

    data = get_climate_data(station, start_date, end_date)

    # Check data completeness
    completeness = 1 - (data.isnull().sum() / len(data))

    # Warn about low-quality variables
    low_quality = completeness[completeness < min_completeness]
    if not low_quality.empty:
        print(f"Warning: Low data completeness for {list(low_quality.index)}")

    # Add quality flags
    data.attrs['completeness'] = completeness.to_dict()
    data.attrs['quality_checked'] = True

    return data
```

### 3. Error Handling
- **Always wrap API calls** in try-except blocks
- **Validate coordinates** before creating GeoCoordinates objects
- **Check station types** before requesting data

```python
# Good practice: comprehensive error handling
def safe_get_climate_data(station_code, start_date, end_date):
    """Safely retrieve climate data with comprehensive error handling"""

    try:
        stations = InmetStations()
        station = stations[station_code]

        # Validate station type
        if station.type_of_operation != "Automatic":
            raise ValueError(f"Station {station_code} is not automatic")

        # Check if station is operating
        if not station.is_operating:
            print(f"Warning: Station {station_code} is not currently operating")

        # Get data
        data = get_climate_data(station, start_date, end_date)

        if data.empty:
            raise ValueError("No data returned for the specified period")

        return data

    except KeyError:
        print(f"Error: Station {station_code} not found")
        return None
    except ConnectionError:
        print("Error: Could not connect to INMET services")
        return None
    except ValueError as e:
        print(f"Error: {e}")
        return None
    except Exception as e:
        print(f"Unexpected error: {e}")
        return None
```

---

## Performance Tips

1. **Cache station data**: Set `update=False` when initializing `InmetStations` if you don't need the latest station list
2. **Limit search radius**: Use reasonable distance limits when searching for stations
3. **Batch data requests**: Request larger date ranges instead of multiple small requests
4. **Reuse station objects**: Store station references instead of searching repeatedly

---

## Important Notes

- 🔄 **Data Updates**: INMET data is typically updated hourly for automatic stations
- 🌍 **Timezone**: All timestamps are in UTC-3 (Brazil standard time)
- 💾 **Caching**: Station metadata is cached locally in `/tmp/weather_stations.obj`
- 🌐 **Dependencies**: Requires active internet connection for data retrieval
- 📊 **Data Availability**: Historical data availability varies by station and date range
- ⚠️ **Rate Limits**: Be mindful of API rate limits when making frequent requests