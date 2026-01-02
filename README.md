############################################################
# Discord Webhook Sender - All-in-One Termux Setup
# Language: English
# Mobile Only
# No extra files needed
############################################################

# 1️⃣ Update Termux and install Python
pkg update -y && pkg upgrade -y
pkg install python -y

# 2️⃣ Install required Python packages
pip install requests pyperclip

# 3️⃣ Launch the all-in-one Python GUI webhook sender
python3 - << 'END_PYTHON'
import requests
import tkinter as tk
from tkinter import messagebox
import pyperclip

# Function to send webhook
def send_webhook():
    url = entry_webhook.get().strip()
    message = entry_message.get("1.0", tk.END).strip()
    username = entry_username.get().strip()
    if not url or not message:
        messagebox.showerror("Error", "Webhook URL and message are required.")
        return
    data = {"content": message}
    if username:
        data["username"] = username
    try:
        response = requests.post(url, json=data)
        if response.status_code in [200, 204]:
            lbl_status.config(text="✅ Message sent successfully!", fg="green")
        else:
            lbl_status.config(text=f"❌ Failed. Status: {response.status_code}", fg="red")
    except Exception as e:
        lbl_status.config(text=f"⚠ Error: {str(e)}", fg="red")

# Function to paste webhook from clipboard
def paste_webhook():
    entry_webhook.delete(0, tk.END)
    entry_webhook.insert(0, pyperclip.paste())

# GUI Setup
root = tk.Tk()
root.title("Discord Webhook Sender")
root.geometry("450x350")
root.resizable(False, False)

tk.Label(root, text="Webhook URL:").pack(pady=(10, 0))
entry_webhook = tk.Entry(root, width=60)
entry_webhook.pack()
tk.Button(root, text="Paste from Clipboard", command=paste_webhook).pack(pady=(5, 10))

tk.Label(root, text="Message:").pack()
entry_message = tk.Text(root, height=6, width=60)
entry_message.pack(pady=(0, 10))

tk.Label(root, text="Username (optional):").pack()
entry_username = tk.Entry(root, width=60)
entry_username.pack(pady=(0, 10))

tk.Button(root, text="Send", command=send_webhook, bg="#7289DA", fg="white", font=("Arial", 12, "bold")).pack(pady=(5, 10))
lbl_status = tk.Label(root, text="", font=("Arial", 10))
lbl_status.pack()

root.mainloop()
END_PYTHON

############################################################
# 📖 Instructions (Everything in one place):
#
# 1. Open Termux on your Android device.
# 2. Copy this ENTIRE block of code.
# 3. Paste it into Termux and press Enter.
# 4. Termux will:
#    • Update packages
#    • Install Python
#    • Install required Python packages (requests, pyperclip)
#    • Launch the GUI webhook sender
# 5. In the GUI:
#    • Paste your Discord webhook URL (or click "Paste from Clipboard")
#    • Type your message
#    • Optionally set a username
#    • Click "Send" to test if the webhook works
# 6. Status updates will appear below the button.
#
# ✅ No extra files are created
# ✅ Works completely on mobile Termux
# ✅ Everything is self-contained
############################################################
