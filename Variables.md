# Below is an overview of how to define and use different types of variables
### #define

You can define variables with #define. For example,
![image](https://user-images.githubusercontent.com/92002241/169972751-bba595e4-640f-4601-af81-94634950f1f3.png)

Wherever example is mentioned will be replaced with a '2'. For example:

![image](https://user-images.githubusercontent.com/92002241/169972984-ff0b7067-e090-4eb5-83e4-a2e57a87f783.png)
![image](https://user-images.githubusercontent.com/92002241/169973825-4ee948f2-cc1c-4309-9966-0f2d862d5ee1.png)
![image](https://user-images.githubusercontent.com/92002241/169973878-fec5d6a1-a69d-4e08-81c2-84494c279844.png)

Anywhere where the text is will be replaced with a 2. It does not matter if there is other text or numbers around it. This is shown in examples 2 and 3

### var

Allows you to define a temporary variable which will only be saved for the current session. Unlike #define type variables, these variables are only replaced if they are are referenced by themselves. For example:

![image](https://user-images.githubusercontent.com/92002241/169974356-b360cbeb-fde7-45ee-b0e3-5b173241a938.png)
![image](https://user-images.githubusercontent.com/92002241/169974481-273bba33-f2da-42e9-ad2a-99c35eb527e9.png)
![image](https://user-images.githubusercontent.com/92002241/169974561-ea2e2eec-3b1c-452d-8749-e1d66cc0cf7d.png)

As you can see, similarly to #define, in 'var', examples 1&3 work. But since the variable name is technically different in example 2, it is not recognized as a variable to be replaced.

### #defunc

Allows the user to define a custom function with its own parameters. Like #define, result is saved to a file, so can be used over multiple sessions. These can be defined like so:

![image](https://user-images.githubusercontent.com/92002241/169975736-67346654-91cc-408c-979c-538a3e9b70e5.png)

These example functions can be used like so:

![image](https://user-images.githubusercontent.com/92002241/169975422-a9a069e0-9b1b-4d24-af40-6fcf38f0601a.png)
![image](https://user-images.githubusercontent.com/92002241/169975756-36afc802-2091-43f5-876f-8bf7c4ee0fb1.png)

The way variables here work is similar to '#define', rather than 'var'. This means that this function will not work:

![image](https://user-images.githubusercontent.com/92002241/169976021-1a2fb4c8-11c2-47a2-887f-711d1af9fcaf.png)

### #del & #delfunc

#del and #delfunc can be used to delete previously defined functions. For example:

![image](https://user-images.githubusercontent.com/92002241/169976262-5f92fe85-313e-4488-a548-342cb9ba1fcd.png)
![image](https://user-images.githubusercontent.com/92002241/169976361-b5334e30-b066-4da1-bd95-9ac1e1542c31.png)
 
### showfunc

Typing 'showfunc' in plain text, will show you all the available functions. This includes System functions as well:
![image](https://user-images.githubusercontent.com/92002241/169976659-a9da38de-29c5-46e2-b3e5-597b00be7178.png)

### dv & dtv

Typing in 'dv' will show all #define's you have, similarly, 'dtv' will show all var's you have:

![image](https://user-images.githubusercontent.com/92002241/169976975-2cbed587-b0e7-4338-8950-445ad67ed647.png)
![image](https://user-images.githubusercontent.com/92002241/169977321-db3dcd26-4a44-4da8-97ad-5c1b4dca1dd9.png)

### cv

Typing in 'cv' will clear all the #define's that you have