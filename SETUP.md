# Setup Instructions 🛠️

Follow these steps to get everything installed. Don't worry if you're new to this - just copy and paste the commands!

## Step 1: Install Python (if you haven't already)
Go to https://www.python.org/downloads/ and download Python 3.10 or newer.

## Step 2: Open Your Terminal/Command Prompt
- **Mac**: Press `Cmd + Space`, type "Terminal", hit Enter
- **Windows**: Press `Windows key`, type "cmd", hit Enter
- **Linux**: Open Terminal (usually Ctrl + Alt + T)

## Step 3: Clone Your Repository
Copy and paste this command (it downloads your project):
```
git clone https://github.com/milabasto/EEG-Project.git
cd EEG-Project
```

## Step 4: Create a Virtual Environment
This keeps your project organized. Copy and paste:
```
python -m venv venv
```

## Step 5: Activate the Virtual Environment
- **Mac/Linux:**
  ```
  source venv/bin/activate
  ```
- **Windows:**
  ```
  venv\Scripts\activate
  ```

You should see `(venv)` appear at the start of your terminal line.

## Step 6: Install the Packages We Need
Copy and paste this (it installs the brain data tools):
```
pip install numpy scipy matplotlib mne requests
```

This will take 1-2 minutes. You'll see it downloading and installing packages.

## Step 7: Verify Installation
Type this to check it worked:
```
python -c "import mne; print('Success! MNE installed')"
```

If you see "Success! MNE installed" - you're done! ✅

## Troubleshooting
- **Command not found?** Make sure you're in the EEG-Project folder (type `pwd` to check)
- **Still stuck?** Let me know the exact error message!

## Next Steps
Once setup is complete, run:
```
python 01_load_data.py
```

This will download real EEG data and show you what we're working with!
