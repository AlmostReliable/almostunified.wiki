 AlmostUnified provides a binding for your scripts to access replacements and more. Also the unification process happens before the `KubeJS` recipe event. Using `AlmostUnified` binding before the recipe event happens will throw an exception as the unification process is not finished yet.

 <table>
<thead>
  <tr>
    <th>Key</th>
    <th>Returns</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>AlmostUnified.getPreferredTagForItem(item)</td>
    <td>Returns the preferred tag for the given item or null</td>
  </tr>
  <tr>
    <td>AlmostUnified.getReplacementForItem(item)</td>
    <td>The unify item for replacement or an empty item</td>
  </tr>
  <tr>
    <td>AlmostUnified.getPreferredItemForTag(tag)</td>
    <td>The unify item or an empty item</td>
  </tr>
  <tr>
    <td>AlmostUnified.getTags()</td>
    <td>A list of tags as strings. This does not return all existing tags! It will just return the list of tags which are used in unification</td>
  </tr>
  <tr>
    <td>AlmostUnified.getItemIds(tag)</td>
    <td>A list of item ids as strings</td>
  </tr>
</tbody>
</table>