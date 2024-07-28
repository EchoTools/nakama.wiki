# Guilds

## Members-only Matchmaking

This mode restricts the available players and game servers to the active guild (set through `/set-lobby`).


A members-only matchmaker (i.e the player `/set-lobby` in a members-only guild) will:

- Exclude any players that do not have the *member* role in the guild.
- Exclude matches that were not created in this guild.
- Exclude game servers not affiliated with the guild. (i.e. have the server-host role)
- Include players with the *member* role, but have not set the members-only guild as active.
- Exclude players in a party where one or more of the party members does not have the members role.
