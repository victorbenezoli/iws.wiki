# 🚀 Usage

Here’s a basic example of how to use IWS:

```python
from iws import InmetStations

stations = InmetStations()

# List available stations
print(stations.list())

# Retrieve data from a specific station
data = stations.get("A001")
print(data.head())
```

You can also filter by region, date range, or variable type.  
More advanced examples are available in the [API Reference](API-Reference).
