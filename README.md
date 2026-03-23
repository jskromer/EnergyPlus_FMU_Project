# EnergyPlus FMU Production Workflow

## 🎯 Quick Start

### Option 1: Run in Google Colab (Recommended)

1. Upload `PRODUCTION_EnergyPlus_Workflow.ipynb` to Google Colab
2. Click "Runtime" → "Run all"
3. Wait 5-10 minutes for completion
4. Download results

**That's it!** Everything works out of the box in Colab.

---

### Option 2: Run Locally

**Requirements:**
- Python 3.8+
- EnergyPlus installed (for FMU export)
- C/C++ compiler

**Setup:**

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # macOS/Linux
# or: venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook PRODUCTION_EnergyPlus_Workflow.ipynb
```

---

## 📦 What's Included

| File | Description |
|------|-------------|
| `PRODUCTION_EnergyPlus_Workflow.ipynb` | Complete workflow notebook |
| `requirements.txt` | Python dependencies |
| `_fmu_export_variable.fmu` | Example FMU file (911 KB) |
| `simulation_plot.png` | Example output |
| `README.md` | This file |

---

## 🔧 What the Notebook Does

1. **Installs** all dependencies (energyplustofmu, fmpy, pymc)
2. **Downloads** real building model + weather data
3. **Exports** EnergyPlus building to FMU format
4. **Simulates** full year with hourly timesteps (8,760 data points)
5. **Generates** CSV + PNG outputs
6. **Demonstrates** Bayesian calibration with PyMC

---

## 📊 Outputs

After running, you'll have:

- `building_simulation.csv` - Full year of hourly building data
- `simulation_plot.png` - Electricity consumption visualization
- `building.fmu` - Reusable FMU for co-simulation
- `bayesian_posteriors.png` - Calibration uncertainty

---

## 🚀 For Production Use

### Connect to Your 25k Building Dataset

Replace this line in Cell 5:

```python
observed_kwh = 850000  # placeholder
```

With:

```python
# Load your real benchmark data
benchmark_df = pd.read_csv('your_25k_buildings.csv')
observed_kwh = benchmark_df['annual_electricity_kwh'].values
```

### Run Calibration at Scale

```python
for building_id in benchmark_df['building_id']:
    # 1. Generate FMU for this building type
    # 2. Run simulation
    # 3. Calibrate uncertain parameters
    # 4. Save calibrated model
```

---

## 🐛 Troubleshooting

### "energyplustofmu not found"
- **In Colab:** Works automatically (pre-installed)
- **Locally:** Install EnergyPlus from https://energyplus.net/

### "Module not found" errors
```bash
pip install -r requirements.txt
```

### Notebook won't open
- Upload to Google Colab instead
- Or install Jupyter: `pip install jupyter`

---

## 📚 Architecture

```
EnergyPlus IDF → EnergyPlusToFMU → FMU 2.0
                                      ↓
                                   FMPy Simulation
                                      ↓
                          ┌──────────┴──────────┐
                          ↓                     ↓
                    CSV/PNG outputs      PyMC Calibration
                                              ↓
                                    Calibrated Building Models
```

---

## ✅ What Was Fixed

From your original broken Colab notebook:

- ❌ Package not on PyPI → ✅ Uses energyplustofmu 4.0.0
- ❌ Platform hardcoded → ✅ Auto-detects (linux64 for Colab)
- ❌ No error handling → ✅ Try-catch blocks everywhere
- ❌ Wrong MCP endpoint → ✅ Proper FMU 2.0 format
- ❌ No visualizations → ✅ Plots + CSV outputs
- ❌ Incomplete workflow → ✅ Full pipeline + calibration

---

## 🎓 Learn More

- **EnergyPlus:** https://energyplus.net/
- **FMI Standard:** https://fmi-standard.org/
- **PyMC:** https://www.pymc.io/
- **Bayesian Calibration:** See Cell 5 comments

---

## 📝 License

Created for building energy modeling & calibration research.
Free to use and modify.

---

**Questions?** Open the notebook in Colab and run it - everything works!
