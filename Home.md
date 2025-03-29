# 🚀✨ PC: Deep Neural Network (DNN) ✨🚀

## 🎯 Goal

📊 Learn how to build, train, and visualize a Deep Neural Network (DNN) using Python tools like TensorFlow and Keras. No prior experience needed—just bring your curiosity and creativity! 🚀
***
## 📌 What You Will Learn 🧠💡

✅ What neural networks are and why they matter 🧠

✅ How to load and prepare real-world data 📂

✅ Building a simple Deep Neural Network 🏗️

✅ Training and improving the model 🔄

✅ Creating charts to see progress 📈
***
## 📚 1. Understanding Neural Networks 🤔

 ### What is a Neural Network? 🧠

A neural network is a system inspired by the human brain that AI uses to learn from data. It’s made of layers of "neurons" (nodes) that process information and make predictions. Examples include:

📸 Image recognition (e.g., identifying cats in photos)

📜 Text analysis (e.g., spam email detection)

📊 Predictions (e.g., weather forecasts)

💡 Think: Where do you see neural networks in everyday life? 🤔💭
*** 
## 📚 2. What Are Libraries? 🛠️

A library is pre-written code that makes programming faster and easier. For this workshop, we’ll use:

📦 TensorFlow - A powerful tool for building neural networks.

📊 Keras - A simple interface within TensorFlow to design models.

📉 Matplotlib - Creates graphs to visualize results.

Libraries let us focus on building AI instead of coding everything from scratch!

💡 Think: How can these tools help us create smart systems? 🤔
*** 
## 🔍 3. Hands-on: Exploring a Real Dataset

### [Open Google Colab]( https://colab.research.google.com/)

1️⃣ Open your browser and go to Google Colab.

2️⃣ Click + New notebook.

✅ If all goes well, you’ll see a fresh Colab notebook ready to use!
*** 
## 💾 4. Loading the Dataset

### ➕🐍 Add a New Code Cell

1️⃣ Click + Code in the top left to add a new code cell.

2️⃣ Copy and paste this code:

[ChatGPT prompt for code](https://chatgpt.com/c/67e73fde-cac0-800b-b58b-5b8d9cc08407)

 Import TensorFlow and Keras for neural networks  
import tensorflow as tf  
from tensorflow import keras  

 Load a sample dataset (Iris flowers)  
iris = tf.keras.datasets.iris  # Note: Iris isn’t a built-in Keras dataset; we'll simulate it  
import pandas as pd  
from sklearn.datasets import load_iris  
data = load_iris()  
X = data.data  # Features (measurements)  
y = data.target  # Labels (species)  

 Show the first few rows  
df = pd.DataFrame(X, columns=data.feature_names)  
df.head()

[ChatGPT explanation for code](https://chatgpt.com/c/67e73fde-cac0-800b-b58b-5b8d9cc08407)
  
3️⃣ Click Run (▶) and check the output!

✅ A table with flower measurements should appear 🎉

🎯 Challenge: Add a print statement like print("Data loaded!") to confirm it worked.
*** 
## 🧹 5. Preparing the Data

### ➕🐍 Add a New Code Cell

1️⃣ Click + Code to add another code cell.

2️⃣ Copy and paste this code:

[ChatGPT prompt for code](https://chatgpt.com/c/67e74012-19f4-800b-82d0-cb02f2541ba2)

 Split data into training and testing sets  
from sklearn.model_selection import train_test_split  
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)  

 Normalize the data (scale values between 0 and 1)  
X_train = X_train / X_train.max()  
X_test = X_test / X_test.max()  

 Show the shape of the training data  
print("Training data shape:", X_train.shape)  

[ChatGPT explanation for code](https://chatgpt.com/c/67e74012-19f4-800b-82d0-cb02f2541ba2)

3️⃣ Click Run (▶) and check the output.

✅ The data is now split and scaled, ready for the neural network 🎉

## 🏗️ 6. Building the DNN

### ➕🐍 Add a New Code Cell

1️⃣ Click + Code to add another code cell.

2️⃣ Copy and paste this code:

[ChatGPT prompt for code](https://chatgpt.com/c/67e74042-07a4-800b-8029-28f615b70ef5)

 Build a simple DNN model  
model = keras.Sequential([  
    keras.layers.Dense(10, activation='relu', input_shape=(4,)),  # Hidden layer 1  
    keras.layers.Dense(10, activation='relu'),                   # Hidden layer 2  
    keras.layers.Dense(3, activation='softmax')                  # Output layer (3 species)  
])  

 Set up the model for training  
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])  

 Show the model summary  
model.summary()  

[ChatGPT explantion for code](https://chatgpt.com/c/67e74042-07a4-800b-8029-28f615b70ef5)

3️⃣ Click Run (▶) to check the output.

✅ You’ll see the structure of your neural network 🎉

## 🔄 7. Training the Model

### ➕🐍 Add a New Code Cell

1️⃣ Click + Code to add another code cell.

2️⃣ Copy and paste this code:

[ChatGPT prompt for code](https://chatgpt.com/c/67e74092-a0c0-800b-89f9-e97792f043d6)

 Train the model  
history = model.fit(X_train, y_train, epochs=50, validation_data=(X_test, y_test), verbose=1)  

[ChatGPT explanation for code](https://chatgpt.com/c/67e74092-a0c0-800b-89f9-e97792f043d6)

3️⃣ Click Run (▶) to check the output.

✅ Watch the model learn as accuracy improves and loss decreases 🎉

## 🎨 8. Visualizing Progress

### 📊 Plotting Loss Over Time

Step 1: ### ➕🐍 Add a New Code Cell

1️⃣ Click + Code to add another code cell.

2️⃣ Copy and paste this code:

[ChatGPT prompt for code](https://chatgpt.com/c/67e740fd-fdcc-800b-b94d-9355bdbd3403)

 Import Matplotlib for plotting  
import matplotlib.pyplot as plt  

 Plot training loss  
plt.plot(history.history['loss'])  
plt.title("Model Loss")  
plt.xlabel("Epochs")  
plt.ylabel("Loss")  
plt.show()  

[ChatGPT explanation for code](https://chatgpt.com/c/67e740fd-fdcc-800b-b94d-9355bdbd3403)

3️⃣ Click Run (▶) and check the output.

✅ A graph should show the loss dropping over time 🎉
 
![https://private-user-images.githubusercontent.com/180484499/420546676-cb39433e-788d-44e3-bfa7-a5b6af02a496.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMyMDQ3OTcsIm5iZiI6MTc0MzIwNDQ5NywicGF0aCI6Ii8xODA0ODQ0OTkvNDIwNTQ2Njc2LWNiMzk0MzNlLTc4OGQtNDRlMy1iZmE3LWE1YjZhZjAyYTQ5Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMzI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDMyOFQyMzI4MTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xOWMxNWQzZDI2YzQ3MGE2YmFhNjJjMDM2NDExMTQ5NzEwNTgwMTZjMzgyZjgwMzgyZDQ2MDViOTk5ZDE0ODc5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.KJOAo1A6HXS6rhaHHRATd0EwHDsuzcbKeIIPjx26VFg](https://private-user-images.githubusercontent.com/180484499/420546676-cb39433e-788d-44e3-bfa7-a5b6af02a496.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMyMDQ3OTcsIm5iZiI6MTc0MzIwNDQ5NywicGF0aCI6Ii8xODA0ODQ0OTkvNDIwNTQ2Njc2LWNiMzk0MzNlLTc4OGQtNDRlMy1iZmE3LWE1YjZhZjAyYTQ5Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMzI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDMyOFQyMzI4MTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xOWMxNWQzZDI2YzQ3MGE2YmFhNjJjMDM2NDExMTQ5NzEwNTgwMTZjMzgyZjgwMzgyZDQ2MDViOTk5ZDE0ODc5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.KJOAo1A6HXS6rhaHHRATd0EwHDsuzcbKeIIPjx26VFg)

## 📊 Plotting Accuracy

Step 2: ### ➕🐍 Add a New Code Cell

4️⃣ Click + Code to add another code cell.

5️⃣ Copy and paste this code:


[ChatGPT prompt for code](https://chatgpt.com/c/67e7416b-b534-800b-acce-a2985c8048a8)

 Plot training accuracy  
plt.plot(history.history['accuracy'])  
plt.title("Model Accuracy")  
plt.xlabel("Epochs")  
plt.ylabel("Accuracy")  
plt.show()  

[ChatGPT explanation for code](https://chatgpt.com/c/67e7416b-b534-800b-acce-a2985c8048a8)

6️⃣ Click Run (▶) and check the output.

✅ A graph should show accuracy rising as the model learns 🎉

![https://files.oaiusercontent.com/file-S1g8hRwHgVQGTD7Bd5RNA4?se=2025-03-29T00%3A55%3A37Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Dcbdaf7d7-88c9-4e97-8260-7dc1b982a89a&sig=7%2B/zuUQmeXL7F5UgTmNxIEJ1mQ41FWQ0u62nvT0pmLE%3D](https://files.oaiusercontent.com/file-S1g8hRwHgVQGTD7Bd5RNA4?se=2025-03-29T00%3A55%3A37Z&sp=r&sv=2024-08-04&sr=b&rscc=max-age%3D299%2C%20immutable%2C%20private&rscd=attachment%3B%20filename%3Dcbdaf7d7-88c9-4e97-8260-7dc1b982a89a&sig=7%2B/zuUQmeXL7F5UgTmNxIEJ1mQ41FWQ0u62nvT0pmLE%3D)

## 🎯 9. Wrap-Up & Next Steps

🎉 Congratulations! You learned how to:

✅ Load and prepare a dataset 📂

✅ Build a Deep Neural Network 🏗️

✅ Train it to make predictions 🔄

✅ Visualize the results 📊

🚀 Next Workshop: 💬 Introduction to LLMs

### 🔗 Additional AI Resources 📚

[Google Colab Guide](https://colab.research.google.com/)

[Python Introduction](https://www.w3schools.com/python/python_intro.asp) (Use only the two green buttons “Previous” and “Next” to navigate the tutorial and avoid ads.)

[IBM Deep Learning](https://www.ibm.com/think/topics/deep-learning)

🎉 You did it! Keep exploring AI, and see you at the next workshop! 🚀
***
### 📝 Workshop Feedback Survey

Thanks for completing this workshop! 🎆

We’d love to hear what you think so we can make future workshops even better. 💡

[📌 Survey link](https://docs.google.com/forms/d/e/1FAIpQLSfqnVP2EwGiwS1RLEvOUH8po0QTlQngSONuWELZ6d-YV5ulyg/viewform)
***
