Prop Hunt: X also have additional hooks to provide more flexibility when customizing the gamemode.

Realm Legend:  
🔵 Server  
🟠 Client

### `PH_AddSplashHelpButton`
Realm: 🟠 Client
Usage: Used to add new Selection Button on Screen Splash menu (F1 Menu)

Args:
- `HelpButton` table containing information to add button for painting. See example below.

Example:
```lua
hook.Add("PH_AddSplashHelpButton", "ButtonHelpTest", function(helpwnd)
    local help = helpwnd:AddSelectButton("A Button", function()
        chat.AddText(Color(255,255,255), "You pressed the Test button. Congrats!")
    end)
    -- Add the background colour
    help.m_colBackground = Color(255,255,0)
end)
```