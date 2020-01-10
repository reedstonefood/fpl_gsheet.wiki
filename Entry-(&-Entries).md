# Entry

transfers = an array based on the "history" object of https://fantasy.premierleague.com/api/entry/#{id}/transfers/

history = A history of the performance of the team, using the API https://fantasy.premierleague.com/api/entry/#{id}/history/

chips

summary

past_season

gameweek_history

picks = An array of Picks representing the players currently picked by the Entry

# Entries

An efficient Hash to hold many Entry objects.

Simply use it as a hash, eg to call Entry 123456, just say Entries[123456]. It will load up the Entry if it hasn't yet been accessed, or else will get it from cache.