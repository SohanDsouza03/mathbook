# How to Run Math Book

Since you have all the dependencies (`node_modules`, `venv`) and configuration (`.env`) included, you just need to start the servers.

## 1. Start the Backend

Open a terminal in the project folder and run:

```bash
cd "math book be"
source venv/bin/activate
python main.py
```

*The backend server will start at `http://localhost:8900`.*

## 2. Start the Frontend

Open a **new** terminal window/tab in the project folder and run:

```bash
cd "math book fe"
npm run dev
```

*The frontend will start at `http://localhost:5173`.*

---

### ⚠️ Troubleshooting

If you see errors related to paths or modules not being found (common when moving `venv` or `node_modules` between computers):

**Fix Backend:**
1. Delete the `venv` folder inside `math book be`.
2. Run:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

**Fix Frontend:**
1. Delete the `node_modules` folder inside `math book fe`.
2. Run:
   ```bash
   npm install
   ```
