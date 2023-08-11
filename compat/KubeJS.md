The [KubeJS] integration provides utility functions for your scripts to easily make use of the unification process in your custom recipes.

**Note:** The unification runs before the `recipes` event. Using the `AlmostUnified` binding before the recipe event fires will throw an exception because the unification is not finished yet.

<table>
  <thead>
    <tr>
      <th>Function</th>
      <th>Returns</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AlmostUnified.getPreferredTagForItem(item)</td>
      <td>Returns the preferred tag for the given item or null.</td>
    </tr>
    <tr>
      <td>AlmostUnified.getReplacementForItem(item)</td>
      <td>Returns the item that was used to replace the given item.</td>
    </tr>
    <tr>
      <td>AlmostUnified.getPreferredItemForTag(tag)</td>
      <td>Returns the dominant item for the given tag.</td>
    </tr>
    <tr>
      <td>AlmostUnified.getTags()</td>
      <td>Returns a list of tags as strings. This does not return all existing tags! It will just return the list of tags which are used in the unification.</td>
    </tr>
    <tr>
      <td>AlmostUnified.getItemIds(tag)</td>
      <td>Returns the list of all item ids as strings in the given tag. It will only accept tags from the config.</td>
    </tr>
    <tr>
      <td>AlmostUnified.getUnifyConfig()</td>
      <td>Returns the unify config object.<br>You can look at <a href="https://github.com/AlmostReliable/almostunified/blob/1.19.2/Common/src/main/java/com/almostreliable/unified/config/UnifyConfig.java">this class</a> for available methods.</td>
    </tr>
  </tbody>
</table>


<!-- Links -->
[kubejs]: https://www.curseforge.com/minecraft/mc-mods/kubejs
