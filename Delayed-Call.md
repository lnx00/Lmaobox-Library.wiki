### DelayedCall

Delayed Calls allow you to run a given function in the future (after a given amount of time).

## Examples

Print "Hello, future!" after 2 seconds:
```lua
DelayedCall(2, function ()
    print("Hello, future!")
end)
```