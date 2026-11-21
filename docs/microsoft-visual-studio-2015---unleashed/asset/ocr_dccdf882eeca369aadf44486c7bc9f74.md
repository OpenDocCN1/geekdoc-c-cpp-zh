```
<tbody ng-repeat="entry in logEntries">
    <tr>
        <td><span ng-bind="entry.Id"></span></td>
        <td>
            <input type="text" ng-model="entry.Description" />
        </td>
        <td>
            <input type="text" ng-model="entry.TimeMinutes" />
        </td>
        <td>
            <input type="text" ng-model="entry.DistanceMiles" />
        </td>
        <td align="center">
            <span ng-bind="setPace(entry.TimeMinutes, entry.DistanceMiles)"></span>
        </td>
        @*<td><a href="#">Delete</a></td>*@
    </tr>
</tbody>
```