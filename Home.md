**IN CLASS ASSIGNMENT 1**

**Steps to clone:
1. `git clone https://architkhullar19@bitbucket.org/apate190/inclass01.git`
2. Open the android project in the Android Studio using the root repository InClass01, to run the Client side.**


1. API DESIGN:
The home page of the application has the features to login or sign up. The user enters the username and password and clicks login. The username and password are parsed as JSON string and sent in the JSON body. 
When the user clicks on Sign Up, the registration page opens. It takes the user’s name, age, address, weight, username and password. These details are parsed as JSON string and sent in the JSON body.

2. IMPLEMENTATION:
The API is created using node.js and MongoDB which is hosted using the Atlas Cloud.
![aws hosted MongoDb instance on Atlas cloud.jpg](https://bitbucket.org/repo/oLzL486/images/1600994721-aws%20hosted%20MongoDb%20instance%20on%20Atlas%20cloud.jpg)

3. API ROUTES:
Login API: ec2-18-216-97-75.us-east-2.compute.amazonaws.com:3000/signin 
![Sign In.png](https://bitbucket.org/repo/oLzL486/images/1402450792-Sign%20In.png)

Sign Up API: ec2-18-216-97-75.us-east-2.compute.amazonaws.com:3000/register
![Register.png](https://bitbucket.org/repo/oLzL486/images/2521607992-Register.png)

Display API: ec2-18-216-97-75.us-east-2.compute.amazonaws.com:3000/display
![Display.png](https://bitbucket.org/repo/oLzL486/images/2923240309-Display.png)

Edit API: ec2-18-216-97-75.us-east-2.compute.amazonaws.com:3000/edit
![Edit (Header).png](https://bitbucket.org/repo/oLzL486/images/317073359-Edit%20(Header).png)
![Edit (body).png](https://bitbucket.org/repo/oLzL486/images/4263562403-Edit%20(body).png)

 
4. ASSUMPTIONS ON AUTHENTICATION:
For a user to sign up, it is a must for him to enter all the details like name, age, address, weight, username and password. None of the fields can be left blank.
We are not checking if username and password are unique. Therefore, we assume that every person is just registering for once and they should remember their credentials. 

5. TECHNOLOGIES USED:
Node.js Version 8.11.4
NPM Version 6.4.1
MongoDB Shell Version 4.0.2
Amazon EC2 Instance 
![1110f873-0cc3-465b-bf55-9f86eb3bc85c.jpg](https://bitbucket.org/repo/oLzL486/images/1844054052-1110f873-0cc3-465b-bf55-9f86eb3bc85c.jpg)
![ec098bdc-c47e-49d7-b323-074648f1148a.jpg](https://bitbucket.org/repo/oLzL486/images/3531095807-ec098bdc-c47e-49d7-b323-074648f1148a.jpg)
![508b35ec-5054-4495-9caf-2825496aabc2.jpg](https://bitbucket.org/repo/oLzL486/images/2853904915-508b35ec-5054-4495-9caf-2825496aabc2.jpg)
