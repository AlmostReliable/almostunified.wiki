## Description

The debug config can be used to track potential errors in the unification process.

Location: `config/almostunified/debug.json`<br>
Dumps location: `logs/almostunified`<br>
If you don't find the config, make sure you already loaded a world once.

**Note:** This config should not be shipped to the end user as it may produce large log files.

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
      <td>dumpTagMap</td>
      <td>Dumps the generated tag map based on the <b>unify.json</b> config.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpDuplicates</td>
      <td>Dumps all recipe duplicates. This will also dump recipes that were replaced.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpUnification</td>
      <td>Dumps all unified recipes. This will also dump original JSONs.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpOverview</td>
      <td>Dumps an overview about the whole unification process.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpRecipes</td>
      <td>Dumps all recipes before and after the unification process.</td>
      <td>true or false</td>
    </tr>
  </tbody>
</table>

## Default Config

Note: Forge and Fabric default configs are equal

```json
{
  "dumpTagMap": false,
  "dumpDuplicates": false,
  "dumpUnification": false,
  "dumpOverview": false,
  "dumpRecipes": false
}
```
