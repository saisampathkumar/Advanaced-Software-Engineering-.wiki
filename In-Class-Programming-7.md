### **Name**: Sai Sampath Kumar Raigiri

### **Class Id**: 41

### **Mail Id**: srtwr@mail.umkc.edu

### **Professor**: Yug Yung Lee

### **Course**: CS5551-Advanced Software Engineering

## Team Details:
* Sai Sampath Kumar Raigiri : Class ID 41
* Veeresh Thotigar : Class ID 53

## Assignment Objective:

The main purpose of this assignment is to Create a simple ionic application with Login and Home page.
1. Create your own firebase account enable authentication using email and password.
2. Allow user to register and login to his/her account with their own credentials.
3. Save the images which are taken using camera plugin provided in the application to the user’s respective account such that when he login again it should display the previously stored images.

## Tools Used:
1. Visual Studio Code
2. Command Prompt
3. GitHub Desktop
4. Google Chrome

## Languages Used:
1. HTML
2. Css

## Creating a new Ionic project:

Using the command prompt we have to create an ionic app using the following command

<b>ionic start ICP7 blank</b>

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/Creation%20of%20Ionic%20project.PNG)

By running the above command an ionic app with name ICP7 is build with a blank page in the main activity page.

## Creating Required pages : 

Using the visual studios we can edit the ionic app as shown in the bellow Picture. I have created a <strong> LOGIN </strong> page and <strong> HOME </strong> page as required.

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/code%20picture.png)

The following picture represents the login and registration page. After entering the valid credentials the screen will be redirected to the Home page using <strong> login </strong> button. If we click the <strong> register </strong> button the credentials are saved as in the data base and then the screen will be redirected to the Registration page.

<img src="https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/Login%20Page.png" width="300px" height="500px"/>

We have used the following code to check the credentials using firebase Authentication

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/UserName%20and%20Password.PNG)

## Creating FireBase Account : 

Using <strong> google </strong> account we can create a <strong> FireBase </strong> account to generate the key to access the firebase database. The following picture describes the creation of a firebase account with different login users.

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/Accounts.png)

The following picture describes the generated key 

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/Generated%20key.png)

## Generated Output:

With the valid credentials and registering the screen will be redirected to the home page. we have used a camera Plugin to take some pictures in the Home Page as shown in the following picture.

<img src="https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/Home%20page.png" width="300px" height="500px"/>

Using the developed IONIC application with the help of camera plugin we have uploaded some images which are reflected in the database. The following picture describes the data or pictures stored in the database.

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/saved%20data%20in%20database.png)

The Following picture represents the code used to upload the pictures to the database with certain width and height.

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/uploading%20the%20pictures.PNG)

## Running the developed app:

Using the following command the ionic application is being executed on the web application

<b>ionic serve</b>

using the following command the same ionic application is being executed on the android phone.

<b>ionic start run android</b>

![](https://github.com/saisampathkumar/CS5551_41_ICP/blob/master/ICP7/Documentation/running%20the%20code.PNG)

## Conclusion:

we have learnt how to build an ionic app with a login page and registration page to save user credentials in the firebase database and access data from the database.

## Video Link:

1. Explanation of code:

https://www.youtube.com/watch?v=2l-6AWOOfPs

2. Execution of application in Android Phone:

https://www.youtube.com/watch?v=I6v20_9tqbU

## References Link:

https://ionicframework.com/docs/developer-resources/#

https://www.youtube.com/watch?v=o_Egh1WoKvU

https://www.youtube.com/watch?v=qs2n_poLarc

## Partner's Wiki Page:

https://github.com/veereshthotigar/CS5551_team_1-2_ICP/wiki/In-Class-Programming-7