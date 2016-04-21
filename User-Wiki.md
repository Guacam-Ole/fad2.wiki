# User Wiki

This Wiki tries to help you using the FlashAirDownloader 2 (FAD2). If you still got stuck: [Open an issue](https://github.com/OleAlbers/fad2/issues)  on Github

## Toshiba etc.
I have absolutely nothing to do with Toshiba. I just own a Flashair and needed a better program that those that where offered by the Card.

## Known (Connection) Issues
My personal experiance is that timeouts and disconnects are a normal behaviour on the FlashAir. FAD2 tries to handle these problems as good as possible. But sometimes it just cannot.

### Just try again
Each communication is done up to five times automatically. If that did not work FAD2 acts depending on the command that failed:
* Image Download: A message will Pop up. You have to decide how to handle this
* Thumbnail Download :This will just be ignored and the next Image will be processed
* Delete an Image after download :This will also be ignored.
Honstely I am sorry about that (You can't imagine how angry I got on testing, when this stuff happened all over again). I can't do anything about it

## Requirements
### Hardware
You need a FlashAir (obviously). I tested this with Version 2 of the Card (W-02), but other should work, too.
### Software
You need Windows installed with .NET - Framework 4.0. So WIndows XP or above just should work fine
