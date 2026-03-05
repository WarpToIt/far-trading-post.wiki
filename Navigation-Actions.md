# Navigation Actions
> Actions that navigate the interface provided by the package.

## Screens
```cs
namespace FarTrader.Navigation
{
public enum MenuScreens
{
  Invalid            = 0x00,
  None               = 0x01,
  Login              = 0x11,
  Registration       = 0x12,
  Overview           = 0x21,
  Inventory          = 0x22,
  TradeWith          = 0x23,
  ConfirmationDialog = 0x31,
  TransactionDialog  = 0x32,
  All                = 0xFF,
}
}
```
> [!WARNING]
> I'm not sure if I want to handle this with an enum. At least not generically.

## Actions
- `Open` a specific screen.
- `Close` a specific screen.
- `Show` a specific screen.
- `Hide` a specific screen.
```cs
namespace FarTrader.Navigation
{
public class NavApi : MonoBehaviour
{
  [SerializeField] private LoginScreen login ;

  [SerializeField] private RegistrationScreen registration ;

  [SerializeField] private OverviewScreen overview ;

  [SerializeField] private InventoryScreen inventory ;

  [SerializeField] private TradeWithScreen tradeWith ;

  [SerializeField] private TransactionDialogScreen transactionDialog ;

  [SerializeField] private ConfirmationDialogScreen confirmationDialog ;
  
  private List<INavigableScreen> _allScreens ;
  
  public void CloseAll() => _allScreens.ForEach( (screen) => { screen.Close() ; } ) ;
  
  private Awake()
  {
    _allScreens = new() {
      login,
      registration,
      overview,
      inventory,
      tradeWith,
      transactionDialog,
      confirmationDialog
    } ;
  }
}
}
```

```cs
namespace FarTrader.Navigation
{
public interface INavigableScreen
{
  public MenuScreens Identity { get ; }

  public void Open() ; // Open this screen in its default configuration, if possible.

  public void Close() ; // Cancel any ongoing or pending actions and close this screen.
  
  public void Show() ; // Bring this screen back into view in its current state.

  public void Hide() ; // Remove this screen from view, but preserve its current state.
}
}
```
