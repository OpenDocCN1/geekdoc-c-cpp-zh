```
</div>
<div class="form-group">
    <div class="col-sm-offset-2 col-sm-10">
        <button type="submit"
            class="btn btn-default">
            Submit</button>
    </div>
</div>
<div ngIf="saving">
    Saving...
</div>
</form>
```

# AddPinComponent Controller

Now we can define AddPinComponent. We start by setting up two instance variables:

```
export class AddPinComponent {
    saving = false;
    newPin: Pin;
}
```

We use saving to indicate to the user that the save is in progress and we use newPin to store the Pin we're working with.

```
constructor(@Inject('PinsService') private pinsService: PinsService,
    @Inject('$state') private uiState: IStateService) {
    this.newPin = this.makeNewPin();
}
```

In our constructor we Inject the services, as we discussed above. We also set this.newPin to the value of makeNewPin, which we'll define now: