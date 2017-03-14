---------
() = Optional <br>
[] = Required
________
<table>
  <tr>
    <th>Command <br>(Alias)</th>
    <th>Description</th>
    <th>Permission</th>
  </tr>
  <tr>
    <td><code>ticket</code></td>
    <td>Display a dynamic list of commands available to you</td>
    <td>None</td>
  </tr>
  <tr>
    <td><code>ticket open [message]</code> <br><hr><code>modreq [message]</code></td>
    <td>Open a ticket</td>
    <td><code>mmctickets.commands.open</code></td>
  </tr>
  <tr>
    <td><code>ticket read/check (ticketID)</code> <br><hr><code>check (ticketID)</code></td>
    <td>Display a list of open tickets or more detail about a specified ticket</td>
    <td><code>mmctickets.commands.read.self</code> (own tickets)<br><code>mmctickets.commands.read.all</code></td>
  </tr>
  <tr>
    <td><code>ticket check closed</code></td>
    <td>Display a list of closed tickets</td>
    <td><code>mmctickets.commands.read.all</code></td>
  </tr>
  <tr>
    <td><code>ticket check held</code></td>
    <td>Display a list of held tickets</td>
    <td><code>mmctickets.commands.read.all</code></td>
  </tr>
  <tr>
    <td><code>ticket check self</code></td>
    <td>Display a list of tickets you have opened</td>
    <td><code>mmctickets.commands.read.self</code></td>
  </tr>
  <tr>
    <td><code>ticket close [ticketID] (comment)</code></td>
    <td>Display a list of tickets you have opened</td>
    <td><code>mmctickets.commands.read.self</code> (own tickets)<br><code>mmctickets.commands.read.all</code></td>
  </tr>
  <tr>
    <td><code>ticket reopen [ticketID]</code></td>
    <td>Reopen a closed or held ticket</td>
    <td><code>mmctickets.commands.reopen</code></td>
  </tr>
  <tr>
    <td><code>ticket comment [ticketID] [comment]</code></td>
    <td>Add a comment to a ticket</td>
    <td><code>mmcticket.commands.comment</code></td>
  </tr>
  <tr>
    <td><code>ticket claim [ticketID]</code></td>
    <td>Claim a ticket, telling the player and staff you are working on it</td>
    <td><code>mmcticket.commands.claim</code><br>
     <code>mmctickets.bypass.claimed</code> (Allow claiming of tickets claimed by others)</td>
  </tr>
  <tr>
    <td><code>ticket unclaim [ticketID]</code></td>
    <td>Unclaim a ticket, telling the player and staff you are no longer working on it</td>
    <td><code>mmcticket.commands.unclaim</code><br>
     <code>mmctickets.bypass.claimed</code> (Allow unclaiming of tickets not claimed by you)</td></td>
  </tr>
  <tr>
    <td><code>ticket teleport [ticketID]</code></td>
    <td>Teleport to the location a ticket was created</td>
    <td><code>mmcticket.commands.teleport</code></td>
  </tr>
  <tr>
    <td><code>ticket assign [player]</code></td>
    <td>Assign a staff member to a ticket</td>
    <td><code>mmcticket.commands.assign</code></td>
  </tr>
  <tr>
    <td><code>ticket hold [ticketID]</code></td>
    <td>Put a ticket on hold</td>
    <td><code>mmcticket.commands.hold</code></td>
  </tr>
  <tr>
    <td><code>ticket ban [player]</code></td>
    <td>Ban a player from being able to create tickets</td>
    <td><code>mmcticket.commands.ban</code></td>
  </tr>
  <tr>
    <td><code>ticket unban [player]</code></td>
    <td>Unban a player to allow them to create tickets</td>
    <td><code>mmcticket.commands.ban</code></td>
  </tr>
  <tr>
    <td><code>ticket reload</code></td>
    <td>Reload ticket & player data</td>
    <td><code>mmcticket.commands.reload</code></td>
  </tr>
  <tr>
    <td><code>stafflist</code></td>
    <td>Display a list of currently online staff members</td>
    <td><code>mmcticket.commands.stafflist</code><br>
        <code>mmctickets.staff</code> is required to appear</td>
  </tr>
</table>