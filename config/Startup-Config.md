## Description

The startup config can be used to toggle options that only take effect upon starting the game. Changes inside of it are not reloadable and require a full game restart.

Location: `config/almostunified/startup.json`<br>
If you don't find the config, make sure you already started the game once.

## Explanation

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
      <th>Values</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>serverOnly</td>
      <td>Starts the mod in server-only mode so clients do not need it. This will still unify all recipes but disables automatic hiding of items in JEI/REI.</td>
      <td>true or false</td>
    </tr>
  </tbody>
</table>

## Default Config

Note: Forge and Fabric default configs are equal

```json
{
  "serverOnly": false
}
```
