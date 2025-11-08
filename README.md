# Interactive Chatbot using Python

## Aim
To design and implement a simple interactive chatbot in Python that can respond to predefined queries, perform message sanitization, and simulate user authentication using an OTP-based login system.

## Equipment Required
- System with Python 3.x installed  
- Google Colab or any Python IDE (VS Code / PyCharm / Jupyter Notebook)  
- Basic knowledge of Python input/output operations  

## Theory
A chatbot is an AI-based conversational program that simulates human-like interactions through text or speech.  
In this project, a command-line chatbot is implemented using Python.

The chatbot includes:
1. A knowledge base for answering basic user queries.  
2. A two-factor authentication (2FA) simulation using email and OTP.  
3. Message sanitization, which detects and censors inappropriate words.  
4. A simple keyword matching mechanism to generate relevant responses.

The chatbot operates using conditional logic and dictionary-based response matching, without requiring machine learning or internet connectivity.

## Algorithm
**Step 1:** Import required Python libraries (`random`, `hashlib`, and `uuid`).  
**Step 2:** Create a dictionary-based knowledge base to store question–answer pairs.  
**Step 3:** Define a function `sanitize()` to identify and censor inappropriate words in user input.  
**Step 4:** Simulate 2FA authentication by generating a random OTP and verifying user input.  
**Step 5:** After successful login, accept user input in a loop and respond based on matching keywords.  
**Step 6:** If the user types “exit”, “quit”, or “bye”, terminate the chatbot with a goodbye message.

## Program

```python
# INTERACTIVE CHATBOT DEMO
# Works directly in Google Colab or any Python 3 environment.

import random, hashlib, uuid

# Knowledge base
KB = {
    "leave": "You have 20 days paid leave per year.",
    "maternity": "Maternity leave is 26 weeks as per policy.",
    "password": "Reset your password using the Self-Service Portal or contact the IT Helpdesk.",
    "vpn": "VPN access is available on request through IT Support.",
    "townhall": "Monthly townhall is held on the first Friday at 4 PM.",
}

# List of inappropriate words
BAD_WORDS = {"damn", "shit", "crap", "stupid", "idiot", "bastard"}

# Function to sanitize messages
def sanitize(msg):
    words = msg.split()
    out = []
    flagged = False
    for w in words:
        lw = ''.join(ch for ch in w if ch.isalpha()).lower()
        if lw in BAD_WORDS:
            out.append(w[0] + "***")
            flagged = True
        else:
            out.append(w)
    return " ".join(out), flagged

# Login simulation
email = input("Enter your email to login: ")
otp = random.randint(100000, 999999)
print(f"(Simulated) OTP sent to {email}: {otp}")
entered = input("Enter OTP: ")

if str(entered) != str(otp):
    print("Incorrect OTP. Login Failed.")
else:
    token = hashlib.sha256((email + str(uuid.uuid4())).encode()).hexdigest()[:16]
    print(f"Login Successful! Session Token: {token}")
    print("\n--- Chatbot Ready ---\n")

    while True:
        msg = input("You: ")

        if msg.lower() in ["exit", "quit", "bye"]:
            print("Bot: Thank you. Have a great day!")
            break

        clean, bad = sanitize(msg)
        if bad:
            print(f"Bot: Please avoid inappropriate language.\nSanitized message: {clean}\n")
            continue

        found = False
        for key in KB:
            if key in msg.lower():
                print("Bot:", KB[key], "\n")
                found = True
                break

        if not found:
            print("Bot: I am not sure about that. Please refer to the organization portal.\n")

```

# Output:
<img width="730" height="273" alt="Screenshot 2025-11-08 102631" src="https://github.com/user-attachments/assets/418ecbd8-08f3-48f7-9b6b-51cdf01a73a0" />
