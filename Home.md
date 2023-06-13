# Application (Android)

### 📌 Introduction

**The kotlin based Workout Video Analysis Android Application** is designed to analyze users' workout videos and provide insightful results. This application access the gallery of the user's mobile phone, load the Workout video, and **send the video to the server** to request analysis. And **display the analysis results**.

Also, you can check your analysis records. it will improve the will of users.

Now we provide 3 workouts(**Push up**, **Pull up**, **Squat**).

---

### 📌 Features

- **Authentification**
    
    The application provides **GoogleLogin API** for user Authentification. After sign in once, the user is automatically signed in. And if user want to sign out, it is possible on ‘my page’.
    
- **Network**
    
    The application use Retrofit2 and OkHttp for the networking with the server. Application posts the analysis request to the server with the data(‘Email_method_timestamp’) through POST message by **Retrofit2**. And **OkHttp** makes application to wait util the response is received. It waits response until 240 seconds. If the response is not received until the maximum time, it returns error. When the “Result” message was recieved from the server, application determines that the analysis is complete, and displays the result data.
    
- **Storage**
    
    The application use the Firebase for the Database. Application use the **Firebase storage** to handle the image datas. Upload the user workout video, and download the analysis results such as graphs and best poses. And use the **Firebase Realtime Database** to get the results of string.
    

---

### 📌 Support

If there is a problem or if you have any questions, please contact us by **email.**

📧 **drj9802@gmail.com**

---