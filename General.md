## DevTools also comes with a bunch of *general* tools. These don't fit into any of the other catogories.

### asci

The asci(value) command can be used to print out a string in a large font. For example:

![image](https://user-images.githubusercontent.com/92002241/169989815-a1abc2b5-9904-41bf-b1c1-77285a183b11.png)
![image](https://user-images.githubusercontent.com/92002241/169989851-2ce15a7b-bf4f-443a-9d14-7c489e55d4b6.png)
![image](https://user-images.githubusercontent.com/92002241/169989942-41b7baf4-59b8-4e56-ba65-0c1701af37fc.png)

As seen in example 3, if the outputted asci value is too long, it will wrap over on the side of the screen and become unreadable.

### basci

Similarly to asci, basci prints out text in a large font. However, it prints it out in a binary font, utilizing only 1's and 0's to make the shape of numbers. The only text that can be inputted is numbers and decimal points. For example:

![image](https://user-images.githubusercontent.com/92002241/169990236-e70baeba-7060-4b24-9ca8-aae66ea7836b.png)
![image](https://user-images.githubusercontent.com/92002241/169990274-ba9baa5f-4dde-41ae-97a8-93cf4ebb1f38.png)
![image](https://user-images.githubusercontent.com/92002241/169990387-ed9f1897-f8c2-47d4-a2e8-281afbc8e655.png)

Again, similarly to the asci command, really long numbers will overflow and not be readable

### avg

Displays the average from a set of numbers. For example:

![image](https://user-images.githubusercontent.com/92002241/169990838-e6d1dc96-1cfe-4842-b37a-5a45f233a6f9.png)
![image](https://user-images.githubusercontent.com/92002241/169990905-20c1e5b8-0b72-4f4b-a7b0-6bb91e78d208.png)
![image](https://user-images.githubusercontent.com/92002241/169990969-04e8dd9c-6b4e-4c6a-ad79-3a502e8bf9b9.png)

As seen in examples 2&3, decimals are supported.

### ati

Does a puzzle like math function on an inputted string. This serves no useful purposes. It can be used like so:

![image](https://user-images.githubusercontent.com/92002241/169991470-8deb6ed2-149d-4600-a2aa-d1d1a1f5ac49.png)
![image](https://user-images.githubusercontent.com/92002241/169991376-debe7bb5-ead4-40c5-b736-b9fa7ff0fd9a.png)
![image](https://user-images.githubusercontent.com/92002241/169991431-69827e82-4b39-4a75-8317-98fc8ac18b16.png)

### booleans

Boolean questions can be inputted in as commands. These work similarly to inline if's in C#. These are in the format **condition == result ? action : otheraction**. Here, the == can be substituted for other conditionary operators, such as <,>,!=. If no other action is specified and the condition results in false, the returned value is zero.

![image](https://user-images.githubusercontent.com/92002241/169991954-7a5746e9-06a5-4085-8f04-17781cd4768a.png)
![image](https://user-images.githubusercontent.com/92002241/169992476-b2f79cf8-9d62-4ba9-bae5-6e8fdb4e9908.png)
![image](https://user-images.githubusercontent.com/92002241/169992663-72973c40-9504-448b-b893-6c937420baae.png)

The resulting actions can just be numbers, like in example 1, or functions like in examples 2&3