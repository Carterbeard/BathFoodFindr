# BathFoodFindr

A local prototype for publishing and browsing surplus food offers on campus.

## Run locally

Install Python 3 and open a terminal in the BathFoodFindr project folder.

### First-time setup

macOS

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python init_db.py
```

Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe init_db.py
```

### Start the app

macOS

```bash
./.venv/bin/python -m flask --app app run --debug
```

Windows (PowerShell)

```powershell
.\.venv\Scripts\python.exe -m flask --app app run --debug
```

Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) and choose Staff
to publish an offer or Student to browse available offers.

Press Ctrl+C in the terminal to stop the app. To start it again later,
rerun the start command for your operating system.

If port 5000 is already in use, add `--port 5001` to the start command and open
[http://127.0.0.1:5001/](http://127.0.0.1:5001/).

## Using the prototype

1. On the home page, select Staff.
2. Start typing a food name, select an item from the catalogue suggestions,
   and click Review item.
3. Check the outlet and recorded allergens. Enter a price, the number of
   portions and a collection time later today, then click Publish offer.
4. The app opens the student listings page. Find the offer you just published
   and check its price, portions, outlet, allergens and collection deadline.
   You can also reach this page by choosing Student from the home page.

The student page checks availability each time it loads. It shows offers with
portions remaining and a future collection deadline, ordered by earliest
deadline first.

The student search, filters, sort selector and Reserve button are interface
placeholders. Accounts and notifications are planned for later iterations.
