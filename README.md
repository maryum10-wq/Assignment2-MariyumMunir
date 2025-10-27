# 📱 Android Authentication App

A simple Android application that demonstrates user authentication workflows — including login, signup, password reset, and main app navigation. Built using **Java** and **Android Studio**.

---

## 🚀 Features

* 🔑 **Login Activity** — allows existing users to sign in securely.
* 📝 **Signup Activity** — enables new users to create an account.
* 🔄 **Reset Password Activity** — lets users change their password after logging in.
* ❓ **Forgot Password Activity** — allows users to reset their password via email verification or OTP.
* 🏠 **Main Activity** — the home screen users access after successful authentication.

---

## 🧩 Tech Stack

* **Language:** Java
* **IDE:** Android Studio
* **Framework:** Android SDK
* **Database:** Firebase Authentication / SQLite (depending on your implementation)
* **Minimum SDK:** 21 (Android 5.0 Lollipop)

---

## 🗂️ Project Structure

```
app/
 ├── java/
 │   └── com.example.yourapp/
 │        ├── LoginActivity.java
 │        ├── SignupActivity.java
 │        ├── ResetPasswordActivity.java
 │        ├── ForgotPasswordActivity.java
 │        └── MainActivity.java
 ├── res/
 │   ├── layout/       # XML layouts for each activity
 │   ├── drawable/     # App icons, backgrounds, etc.
 │   ├── values/       # colors.xml, strings.xml, styles.xml
 └── AndroidManifest.xml
```

---

## ⚙️ Setup Instructions

1. **Clone this repository:**

   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   ```
2. **Open in Android Studio:**

   * Go to **File → Open → Select the cloned folder**.
3. **Configure Firebase (if applicable):**

   * Add your `google-services.json` file under the `app/` directory.
   * Enable Email/Password authentication in Firebase Console.
4. **Build and Run:**

   * Connect a device or start an emulator.
   * Click **Run ▶** in Android Studio.

---

## 🧠 How It Works

1. **User signs up** → data saved in Firebase/DB.
2. **User logs in** → verified against stored credentials.
3. **Forgot password** → sends password reset link or OTP.
4. **Reset password** → allows secure password change.
5. **Main Activity** → displays after successful login.

---

## 🧰 Future Improvements

* Add **Google/Facebook login integration**.
* Implement **Biometric authentication** (Fingerprint/Face ID).
* Improve UI/UX using **Material Design 3**.
* Add **Dark mode support**.

---

## 📸 Screenshots (Optional)

|            Login           |            Signup            |        Main Screen       |
| :------------------------: | :--------------------------: | :----------------------: |
| ![Login](assets/login.png) | ![Signup](assets/signup.png) | ![Main](assets/main.png) |

---

## 👨‍💻 Author

**Mariyum Munir**
📧 [jrkkrr5@gmail.com](mailto:jrkkrr5@gmail.com)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
You are free to use, modify, and distribute this project for educational or commercial purposes.

