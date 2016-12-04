**Class : Client** - Inherits the game class to keep information about the client and access to the game methods.

**SetPortNum - Method** for setting the port number you wish to connect to.

**MessageDecoderChooser** - Takes the information from the server and decides what to do with it.

**MessageDecodeSender** - Takes input from the user and decides what to do with it. Send it to server or run other method etc.

**Class : Game** - Made to keep track of methods that are game related. Gets inherited by the client to control the client via only one instance of the object.

**CreateDice** - method that creates the 6 dices used for the game.

**DisplayUI** - method that creates the user interface in which information will be showed about the game.

**RollDice** - Rolls the dice in to random numbers.

**DisplayDices** - Used within the user interface to display the rolled dices.

**ChooseDice** - method to choose which dices to keep.

**RemoveMore** - if you want to remove more dices after the first one, this method will be called and will allow you to do that.