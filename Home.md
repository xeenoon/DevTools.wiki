Welcome to the BitCalculator wiki!

Here is a summary of the way the app works.
The *original* purpose of the app was to show 64 bit ints as a binary value. I was making a chess game, and storing the moves of different pieces in ulongs and pretended that the way the bits were laid out was in an 8*8 grid. If you type in any number, the program will immediately print out its binary value. For example:

![image](https://user-images.githubusercontent.com/92002241/169676765-b4f6405a-2185-472b-becc-3b03d29ea079.png)
![image](https://user-images.githubusercontent.com/92002241/169676770-2e734bc6-733f-404f-b3d7-474101fdb048.png)

You can also do bitmath with these different numbers. Operators supported: ^,|,&

![image](https://user-images.githubusercontent.com/92002241/169676790-fd2df07d-b55e-4210-8e17-128f8d1b0c56.png)
![image](https://user-images.githubusercontent.com/92002241/169676799-80697595-aac3-4254-aa63-b1800841faba.png)
![image](https://user-images.githubusercontent.com/92002241/169676806-20e1f2f4-68db-48f3-aed4-fcd0fc1cac9d.png)

As mentioned in the readme, this also is a fancy calculator, so you can also type in math equations. Result is printed out in binary, as well as the actual result:

![image](https://user-images.githubusercontent.com/92002241/169676824-eb183241-9cb7-47b2-ac5a-b29617cc5d48.png)

You can also define variables, using #define

![image](https://user-images.githubusercontent.com/92002241/169676842-e7c75b76-219e-4090-8f9d-4624f68d389e.png)

These will save into a file, so if you restart the app and type the name of the variable in, it will be replaced with its value.
If you use *var* to define instead though, it will only save for the current session

![image](https://user-images.githubusercontent.com/92002241/169676896-de67fb29-2f5b-4893-88b0-09b7dd3b306c.png)

You can delete defined variables using #del. You cannot define a variable that already exists.

![image](https://user-images.githubusercontent.com/92002241/169676926-68e1c9b7-0dcf-4e97-b11f-376657357a51.png)

You can define functions that accept parameters using #defunc

![image](https://user-images.githubusercontent.com/92002241/169676999-b4fcb80e-f231-4fd8-94e7-33ce4637b4fe.png)

Defined functions can be deleted with #delfunc

showfunc will print out all the functions you have defined

ran(x,y) will print out a random number between x,y

![image](https://user-images.githubusercontent.com/92002241/169677039-d463e77d-b5a8-4d50-8b0a-2467fb9a47a8.png)

doum will do double math on an equation:

![image](https://user-images.githubusercontent.com/92002241/169677046-90e5ef81-09d1-4840-b8b1-a287d9dc2400.png)

![image](https://user-images.githubusercontent.com/92002241/169677074-65e3b892-9dd5-4647-954d-91dd4c347dfb.png)

You can also do boolean conditions. For example,

![image](https://user-images.githubusercontent.com/92002241/169677096-3d5f10bc-8ef9-4328-9929-ded324a74690.png)

One of the **cooler** features implemented is the ability to open and send data through sockets. For example:

![image](https://user-images.githubusercontent.com/92002241/169677115-01f887f6-e09d-477b-ac18-3354c2ea9427.png)

There is also an *ipconfig* and *nslookup* command. These work the same as in cmd