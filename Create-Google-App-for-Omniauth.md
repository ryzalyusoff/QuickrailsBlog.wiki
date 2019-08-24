1. Go to 
2. On the right hand side of your dashboard navbar, click Go to project > Create New Project
3. Write down your application name
![](https://i.imgur.com/FmfkmcL.png)

4. Your API Manager page will opened up. Here you must enable the Google+ API and Contacts API.
![](https://i.imgur.com/IFIvsc0.jpg)

5. Click Go to Credentials
![](https://i.imgur.com/ha2hWWU.png)

6. Fill in details about your application
![](https://i.imgur.com/VisPGVO.png)

7. Enter Authorised JavaScript origins & Authorised redirect URIs
 **Authorised JavaScript origins:** http://localhost:3000
 **Authorised redirect URIs:** http://localhost:3000/users/auth/google_oauth2/callback


8. After finish steps 3, click Download. It will download the json file which contains your Client ID and Client SECRET.

![](https://i.imgur.com/UtMP8wr.png)

9. After this step, if you haven’t enable Contacts API, you have to do so before started using this API. Otherwise you will get an error.