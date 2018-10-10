**fixtures**
-> array of Fixture objects

**teams**
-> array of Team objects

**players**
-> array of Player objects

**gameweeks**
-> array of Hashes representing the gameweeks (called "events" in the api). Key elements include, id, name, finished, average_entry_score.

**fixtures_for_team(team_id)** - returns all fixtures for the team denoted by team_id, whether they are playing home or away.