* Warning CS0649 "Field is never assigned" disabled by default.
  * It disabled, because it create many warnings in console, but values usually assigned via Editor.
  * To enable it, remove `-nowarn:0649` line from *GameTemplate/Assets/csc.rsp* file
  * Example: `[SerializeField] int warningField` - going to spam this warning even if it assigned via editor