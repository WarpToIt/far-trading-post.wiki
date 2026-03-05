# Navigation Actions
> Actions that navigate the interface provided by the package.

## Screens
```cs
namespace FarTrader.Navigation
{
public enum MenuScreens
{
  Invalid = 0x00,
  None = 0x01,

  Login = 0x12,
  Registration = 0x13,
  Overview = 0x14,
  Inventory = 0x15,
  TradeWith = 0x16,
  
  TransactionDialog = 0x21,  

  All = 0xFF,
}
}
```
> [!WARNING]
> I'm not sure if I want to handle this with an enum. At least not generically.

## Actions
- `Open` a specific screen.
- `Close` a specific screen.
```cs
namespace FarTrader.Navigation
{
public class Api
{
  public void Open(MenuScreens target) ;

  public void Close(MenuScreens target) ;
}
}
```
