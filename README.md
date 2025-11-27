# Child-Safety Airbag Helper (Prototype)

This is a **small interactive prototype** built in **Google Colab** to explore how digital tools can support **child safety in cars**.

The tool helps parents or caregivers get a **simple recommendation** on whether the **front passenger airbag should be deactivated** based on:

- Car (brand/model – limited set for the prototype)
- Child age
- Seating position (front / rear)
- Child seat orientation (rear-facing / forward-facing)

> ⚠️ **Important:** This is a *prototype for study/demo purposes only*. It is **not** an official safety tool. Always follow your car’s manual and national safety recommendations.

---

## Features

- Interactive form using `ipywidgets` in Google Colab.
- Simple, rule-based logic inspired by Swedish child-safety recommendations:
  - Rear-facing child in the **front seat** → **airbag should be OFF**.
  - Young child forward-facing in the **front seat** → **not recommended**, rear seat is safer.
  - Child in the **rear seat** → recommended with appropriate restraint.
- Textual output with:
  - Clear **headline message** (e.g., “Turn OFF the front passenger airbag.”)
  - Short explanation for the recommendation.

---

## How It Works

The notebook contains three main parts:

1. **Setup & Imports**  
   - Installs and imports `ipywidgets` and `IPython.display` for UI components.

2. **Simple Knowledge & Rules**  
   - A tiny list of example cars (e.g., *Volvo XC60*, *VW Golf*).  
   - A function `get_recommendation(...)` that applies basic rules:
     - Uses seating position, child age, and orientation to select a message.

3. **Interactive UI**  
   - Dropdowns for:
     - Car
     - Seating position
     - Child seat orientation  
   - Numeric input for child age  
   - A “Check recommendation” button  
   - An output card that shows the recommendation and explanation.

---

## Running the Prototype

1. Open the Colab notebook:  
   👉 [Open in Google Colab](LINK_TO_YOUR_COLAB_NOTEBOOK)

2. Run all cells (`Runtime` → `Run all`).

3. Scroll to the widget section:
   - Select car
   - Enter child age
   - Choose seating position and seat orientation
   - Click **“Check recommendation”**

4. Read the recommendation card shown below the form.

---

## Limitations

- Covers only a **very small set** of car examples.
- Uses **simplified rules** and does **not** consider all factors (height, exact restraint type, detailed manufacturer rules, etc.).
- Not connected to any real car data or official databases.

This prototype is intended as a **concept demo** to support discussions about **safer interaction design and digital support tools** for child safety in cars.
