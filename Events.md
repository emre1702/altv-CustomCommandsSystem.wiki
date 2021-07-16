## Are there any events?

Yes:  
* BeforeCommandExecute
* AfterCommandExecute

All events are in CustomCommandsSystem.Integration.
Check their comments for more info.

### Example

```csharp
using CustomCommandsSystem.Integration;

public void AddEvents() 
{
    Events.BeforeCommandExecute += BeforeCommandExecute;
    Events.AfterCommandExecute += AfterCommandExecute;
}

private void BeforeCommandExecute(IPlayer player, UserInputData userInputData, object?[] args, CancelEventArgs cancelEventArgs) 
{
    // If we have only one kick method with one parameter and BeforeCommandExecute is triggered
    // the entry in args will be valid and must exists. So there has to be a player entry in args[0]
    if (userInputData.Command == "kick" && args[0] is IPlayer { Name: "Bonus" }) 
    {
        player.SendChatMessage("You can't kick Bonus!!");
        cancelEventArgs.Cancel = true;
        return;
    }
    Console.WriteLine("Executing command");
}

private void AfterCommandExecute(IPlayer player, UserInputData userInputData, object?[] args) 
{
    Console.WriteLine($"Executed command {userInputData.Command}. The text the player wrote: {userInputData.Message}");
}
```