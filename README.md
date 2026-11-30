# VitalYTAnalyzer

A small Go application that retrieves public channel statistics from the YouTube Data API v3.

## Overview

VitalYTAnalyzer requests information for a configured YouTube channel and prints:

- Channel ID
- Channel title
- Subscriber count
- Video count
- Channel creation date

The channel creation date is parsed from the API's RFC 3339 timestamp and displayed as `YYYY-MM-DD`.

## Technology

- **Language:** Go
- **API:** YouTube Data API v3
- **Dependency:** `google.golang.org/api`

## Prerequisites

- Go installed and available on your `PATH`.
- A Google Cloud project with YouTube Data API v3 enabled.
- An API key with access to the YouTube Data API.

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/VitalYTAnalyzer.git
   cd VitalYTAnalyzer
   ```

2. Initialize a Go module if the repository does not already contain one:

   ```bash
   go mod init github.com/LousyCake/VitalYTAnalyzer
   ```

3. Install the Google API client dependency:

   ```bash
   go get google.golang.org/api/youtube/v3
   ```

4. Configure a valid API key in the `apiKey` constant in `main.go`. The target channel ID is also configured in the source.

   **Credential handling:** the current implementation reads the key from source code. Do not commit a real API key. Use a restricted key for local testing and rotate it if it is exposed. Environment-based configuration is a recommended improvement.

## Run

```bash
go run main.go
```

## Example output

The application prints the channel details to standard output. The exact values depend on the configured channel and the API response at the time of execution.

## Implementation notes

This is a focused API-integration example rather than a full analytics platform. It currently queries one configured channel and does not expose command-line flags, persistent storage, or automated tests.

Potential extensions include:

- Reading channel IDs and API credentials from environment variables or command-line flags.
- Adding structured output formats such as JSON or CSV.
- Handling quota errors and transient API failures with clearer diagnostics.
- Adding unit tests around response handling and date parsing.

## License

See the repository's [LICENSE](./LICENSE) file.
