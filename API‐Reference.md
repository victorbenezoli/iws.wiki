# 📚 API Reference

## `InmetStations`

Main class for accessing and managing INMET station data.

### Methods

- `list()` → Returns a list of available station codes  
- `get(code: str)` → Returns a DataFrame with data from the selected station  
- `filter(region: str, start: str, end: str)` → Filters data by region and date range  

### Example

```python
stations = InmetStations()
data = stations.filter(region="SP", start="2023-01-01", end="2023-12-31")
```
