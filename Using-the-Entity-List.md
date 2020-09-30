You may find that you need to change an actor's entity type in order to then change them into an actor that can be manipulated.

Hypothetically, you should only ever need to use the `Player` entity. However, there are additional entity types that can be used.

The valid entity types and their corresponding IDs are:

<table>
<thead>
  <tr>
    <th>None</th>
    <th>00</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Player</td>
    <td>01</td>
  </tr>
  <tr>
    <td>BattleNpc</td>
    <td>02</td>
  </tr>
  <tr>
    <td>EventNpc</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Treasure</td>
    <td>04</td>
  </tr>
  <tr>
    <td>Aetheryte</td>
    <td>05</td>
  </tr>
  <tr>
    <td>GatheringPoint</td>
    <td>06</td>
  </tr>
  <tr>
    <td>EventObj</td>
    <td>07</td>
  </tr>
  <tr>
    <td>MountType</td>
    <td>08</td>
  </tr>
  <tr>
    <td>Minion</td>
    <td>09</td>
  </tr>
  <tr>
    <td>Retainer</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Area</td>
    <td>11</td>
  </tr>
  <tr>
    <td>Housing</td>
    <td>12</td>
  </tr>
  <tr>
    <td>Cutscene</td>
    <td>13</td>
  </tr>
  <tr>
    <td>CardStand</td>
    <td>14</td>
  </tr>
</tbody>
</table>

Please be aware that your game can crash if you change to an entity type that would be otherwise invalid. This is a game limitation, and not something that CMTool can mitigate.