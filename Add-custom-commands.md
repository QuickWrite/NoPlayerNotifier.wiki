Sometimes just the prefix and the [BungeeChat](https://github.com/AuraDevelopmentTeam/BungeeChat2) functionality does not really fit the needs and more needs to be added to the list of things that are listened to.

So the user can easily add custom commands to the list.
```yml
commands:
  test:
    permission: "mypermission.permission"
    aliases:
      - "testhere"
    message:
      - "&bCurrently nobody is online that has the"
      - "  &3mypermission.permission&r permission"
```

With this example the name of the command is `test` and the permission is `mypermission.permission`. The player could also use the name `testhere` for the command as it is the alias.
When no player is online on the server that has the `mypermission.permission`, the message 
```txt
&bCurrently nobody is online that has the
  &3mypermission.permission&r permission
```

is being send to the player that issued the command.