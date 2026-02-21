# Offline Customizable Chatbot 🤖💬

A lightweight, fast, and fully **offline** chatbot built from scratch. Train it on your own data by simply editing a JSON file — no coding required!

## 🚀 Features
- ✅ **100% Offline** — No internet needed, your data stays with you
- ✅ **Customizable** — Change the `intents.json` file to teach it anything
- ✅ **Lightweight & Fast** — Runs smoothly on any laptop
- ✅ **Pre-trained Model Included** — Ready to use right away
- ✅ **Use Cases:** Pharmacy, Restaurant, Customer Support, Personal Assistant, etc.


```

## 🧠 How It Works
1. You define **intents**, **patterns**, and **responses** in `intents.json`
2. The model learns from your custom data
3. Users chat with the bot — it understands their intent and replies accordingly

## 🛠️ Customize It Yourself!

### Example `intents.json` (included):
```json
{
  "intents": [
    {
      "tag": "greeting",
      "patterns": ["Hi there", "How are you", "Is anyone there?", "Hey", "Hola", "Hello", "Good day"],
      "responses": ["Hello, thanks for asking", "Good to see you again", "Hi there, how can I help?"],
      "context": [""]
    },
    {
      "tag": "omid my creator",
      "patterns": ["who is omid?", "programmer", "who is your creator?", "who is your developer", "the best programmer and ai developer", "omid?", "best developer in iran?"],
      "responses": ["omid is a best developer in tehran.", "omid is a programmer and ai developer", "omid in tehran."],
      "context": [""]
    },
    
  ]
}
```

## 🎯 Use Cases
- 🏥 **Pharmacy Bot** — Answer medicine queries, locate pharmacies
- 🍽️ **Restaurant Bot** — Menu info, reservations, hours
- 🏨 **Hotel Bot** — Booking, amenities, check-in info
- 🛍️ **E-commerce Bot** — Product help, order status
- 🧑‍💼 **Personal Assistant** — Custom tasks


## 📦 Dependencies
- Python 3.x
- TensorFlow / Keras
- NLTK
- NumPy
- Pickle

## 🔧 Extending the Bot
Want to add new knowledge?
1. Open `intents.json`
2. Add a new object like this:
```json
{
  "tag": "your_new_topic",
  "patterns": ["question 1", "question 2"],
  "responses": ["answer 1", "answer 2"]
}
```
3. Re-run the training script (if needed)

## 📌 Why This Bot?
- **You own your data** — no cloud, no privacy concerns
- **Fully customizable** — make it yours
- **Lightweight** — runs anywhere
- **Pre-trained + editable** — best of both worlds

## 📧 Contact
Built by Omid Bagheri — feel free to reach out for questions or collaboration!