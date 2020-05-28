Welcome to the Clean-Startup-Class wiki!
this structure used to make the ### startup class more readable, all services set be isolated (folder for database Services, MVC, JWT and so one.
the structure be like it : 
1- Startup class have only one method that install all services (servicesInstallation()).
![services after it](https://ibb.co/m9kLsq6) 
2- this method saved in folder Called (ServicesInstallation) that contain the installation class, interface named  (IServiceInstallation) and folder for each services set.
![files explorer ](https://ibb.co/Fs0J8ws)
each folder for example MVC folder have class that contain all services that related with it.
https://ibb.co/m9kLsq6

by this way each services set class invoke the namespace that need isolated, in the startup class using only the 
ServicesInstallation namespace. 
