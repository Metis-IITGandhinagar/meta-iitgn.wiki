CD to backend
```bash
cd backend
```
### 1. Create the Virtual Environment

Navigate to your project directory and run the following command:

* **Windows:**
```bash
python -m venv .venv

```


* **macOS/Linux:**
```bash
python3 -m venv .venv

```



---

### 2. Activate the Environment

Before installing anything, you must activate the environment so the terminal knows to use it.

* **Windows (Command Prompt):**
```cmd
.venv\Scripts\activate

```


* **Windows (PowerShell):**
```powershell
.venv\Scripts\Activate.ps1

```


* **macOS/Linux:**
```bash
source .venv/bin/activate

```



---

### 3. Install Packages

To manage your dependencies efficiently, it is best practice to keep a `requirements.txt` file. You can install all dependencies from this file by running:

```bash
pip install -r requirements.txt

```

---

### Helpful Workflow Commands

* **Save current environment state:** `pip freeze > requirements.txt`
* **Deactivate the environment:** Simply type `deactivate` in your terminal.