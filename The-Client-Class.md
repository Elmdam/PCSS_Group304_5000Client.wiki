# The Client Class
Here we go in-depth with the client class and its methods.

The client class inherits the game class. The game class is discussed in another page.

The client holds six variables. int port - holds the information about the port (integer) TcpClient Client - holds the information about the client. NetworkStream stream - holds the information about the underlying stream of data. StreamReader reader - a variable that holds the message received from the server StreamWriter writer - opposite of a reader. Holds the information which is being sent to the server.

The Client constructor declares all of the variables above except for port. The port gets declared using a method called SetPortNum. SetPortNum's only function is to set the port when the client connects.

#METHODS

**MessageDecoderChooser** Method primarily build upon a switch statement where the information from the server goes through and gets sent to the right place. This method is the corner stone of the server client relationship.

**MessageDecodeSender** Method build upon the same idea of the the MessageDecoderChooser. It takes the input from the client user and decides where it should go and what it should do. Also a corner stone of the server client relationship and is the counterpart to MessageDecoderSender.

TO BE CONTINUED