# baseball-api-wrapper

A Python wrapper for the official [MLB Stats API](https://statsapi.mlb.com).

## Installation

Install from [PyPI](https://pypi.org/project/baseball-api-wrapper/):

```bash
pip install baseball-api-wrapper
```

### Development

Clone the repo and install in editable mode so changes to the source are reflected immediately:

```bash
git clone https://github.com/pyerra27/baseball-api-wrapper.git
cd baseball-api-wrapper
pip install -e ".[dev]"   # includes pytest, ruff and test dependencies
ruff check .              # import order + unused imports (check only)
```

## Quick Start

```python
from baseball_api_wrapper import get_teams, get_roster, search_players

# List all MLB teams for the 2024 season
teams = get_teams(2024)
for team in teams:
    print(team["id"], team["name"])

# Get the active roster for the New York Yankees (teamId=147)
roster = get_roster(147, season=2024)
for player in roster:
    print(player["person"]["fullName"], player["position"]["name"])

# Search for players by name; each word matches the start of a name
for player in search_players("aaron jud", limit=5):
    print(player["id"], player["fullName"])
```

## Using the Low-Level Client

For endpoints not yet covered by a module, use `MLBStatsClient` directly:

```python
from baseball_api_wrapper import MLBStatsClient

with MLBStatsClient() as client:
    data = client.get("/api/v1/standings", params={"leagueId": 103, "season": 2024})
    print(data)
```

## Project Structure

```
baseball_api_wrapper/          # Installable package
    __init__.py        # Public API surface
    client.py          # Low-level HTTP client (MLBStatsClient, MLBStatsAPIError)
    modules/
        teams.py       # get_teams()
        roster.py      # get_roster()
        players.py     # get_player_info(), get_player_stats(),
                       # get_player_career_splits(), search_players()
        games.py       # get_schedule(), get_boxscore(), get_game_by_pk()
tests/                 # pytest test suite
    test_teams.py
    test_roster.py
    test_players.py
    test_games.py
pyproject.toml         # Build & dependency config
```

## Running Tests

```bash
pytest                        # Run all tests
pytest --cov=baseball_api_wrapper     # Run with coverage report
```

## Error Handling

`MLBStatsClient.get()` raises `MLBStatsAPIError` for HTTP errors (4xx and 5xx).
Network failures such as timeouts and connection errors propagate as
`requests.RequestException` subclasses:

```python
import requests

from baseball_api_wrapper import MLBStatsClient, MLBStatsAPIError

try:
    with MLBStatsClient() as client:
        data = client.get("/api/v1/teams/99999")  # Non-existent team
except MLBStatsAPIError as e:
    print(f"API error {e.status_code}: {e.message}")
except requests.RequestException as e:
    print(f"Request failed: {e}")
```

## License

MIT — see [LICENSE](LICENSE) for details.
