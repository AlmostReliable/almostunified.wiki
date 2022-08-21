This config is useful to find potential errors in the unification. The unify config is located at `config/almostunified/debug.json`. If you don't find the config, make sure you already loaded a world once.<br>
Also this config should normally not be shipped to the end user as it may produce large log files.

All dumps can be found at `logs/almostunified/`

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
    <td>This will dump the generated tag map based on the `unify.json` config.</td>
    <td>true or false</td>
  </tr>
  <tr>
    <td>dumpDuplicates</td>
    <td>Dump all duplicates. This will also list which recipe were replaced through another one.</td>
    <td>true or false</td>
  </tr>
  <tr>
    <td>dumpUnification</td>
    <td>Dump all recipes which were unified. It will dump the original json for a recipe too.</td>
    <td>true or false</td>
  </tr>
  <tr>
    <td>dumpOverview</td>
    <td>Will dump a quick overview about changed things. </td>
    <td>true or false</td>
  </tr>
  <tr>
    <td>dumpRecipes</td>
    <td>This will dump all recipes before and after the unification and the duplication handling. This may be useful for a better overview if some recipes may get lost. </td>
    <td>true or false</td>
  </tr>
</tbody>
</table>