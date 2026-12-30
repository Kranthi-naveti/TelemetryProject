# Python JSON Data Conversion Assessment

## Project Overview
This project converts two different JSON telemetry data formats into a single unified JSON format using Python.

The objective is to transform the input data while maintaining consistency in the output structure.

## Project Structure

```text
TelemetryProject/
│
├── data-1.json
├── data-2.json
├── data-result.json
├── main.py
└── README.md
```

## Technologies Used
- Python 3
- JSON
- Datetime
- Unittest

## Implementation

Two conversion functions are implemented in `main.py`:

### 1. convertFromFormat1(jsonObject)
- Extracts device ID and device type.
- Splits the location string into country, city, area, factory, and section.
- Converts `operationStatus` into `status`.
- Converts `temp` into `temperature`.
- Preserves the timestamp in milliseconds.

### 2. convertFromFormat2(jsonObject)
- Extracts device information from the nested device object.
- Converts the ISO 8601 timestamp into milliseconds since Unix epoch.
- Extracts location details.
- Maps telemetry data into the unified output format.

## How to Run

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Make sure Python 3 is installed.
4. Run the following command:

```bash
python main.py
```

## Testing

The project uses Python's built-in `unittest` module to validate the conversion functions.

Three test cases are included:

- Sanity test – Validates the expected JSON output.
- Format 1 test – Validates conversion from the first JSON format.
- Format 2 test – Validates conversion from the second JSON format.

### Test Results

```text
Ran 3 tests

OK
```

**Status: All 3 unit tests passed successfully.**

## Concepts Learned
- JSON parsing and manipulation.
- Python dictionaries and nested data structures.
- String manipulation using `split()`.
- Date and time conversion.
- Unix epoch timestamps in milliseconds.
- Python functions and conditional statements.
- Unit testing using `unittest`.
- File handling and UTF-8 encoding.

## Conclusion

Successfully implemented both JSON conversion functions to transform different telemetry data formats into a unified structure. Verified the implementation using automated unit tests, with all three tests passing.
