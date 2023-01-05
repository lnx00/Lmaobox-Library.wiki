### DelayedCall

Delayed Calls allow you to run a given function in the future (after a given amount of time).

## Example

```lua
DelayedCall(2, function ()
    print("Hello, future!")
end)
```
This will print "Hello, future!" after 2 seconds.