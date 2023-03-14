### lnxLib.UI.Notify

Allows you to display temporary notifications on the screen.

![Preview](https://i.imgur.com/82THiU6.png)

## Functions

- `.Alert(title[, duration])` Shows a notifcation with a single title (and optional duration).
- `.Simple(title, msg[, duration])` Shows a notification with a title and subline (and optional duration).
- `.Push(data)`
Pushes a notification with custom data.
The `data` parameter is a table with the optional values `Duration` (seconds), `Title` and `Content`.
- `.Pop(id)` Removes the notification with the given id.