The debug config can be used to track potential errors in the unification process.

Location: `config/almostunified/debug.json`<br>
If you don't find the config, make sure you already loaded a world once.

**Note:** This config should not be shipped to the end user as it may produce large log files.

Dumps location: `logs/almostunified`

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
      <th>Example</th>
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
      <td>Dumps all duplicates. This will also list which recipes were replaced.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpUnification</td>
      <td>Dumps all recipes which were unified. It will dump the original JSON too.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpOverview</td>
      <td>Dumps an overview about changed things.</td>
      <td>true or false</td>
    </tr>
    <tr>
      <td>dumpRecipes</td>
      <td>Dumps all recipes before and after the unification and the duplication handling. This may be useful for a better overview if some recipes may get lost.</td>
      <td>true or false</td>
    </tr>
  </tbody>
</table>
