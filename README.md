# 🕰️ Python Digital Clock (Tkinter)

A simple, graphical digital clock application built using Python's built-in **Tkinter** library.

## ✨ Features

* **Real-time Display:** Shows the current time in $\text{HH:MM:SS}$ format.
* **AM/PM Indicator:** Includes the AM or PM designator.
* **Date Display:** Shows the current date in $\text{MM/DD/YY}$ format.
* **Custom Styling:** Utilizes a **bold**, large font with a **yellow** background and **black** text for high visibility.

## 🚀 Getting Started

### Prerequisites

You need to have **Python 3** installed on your system. The **Tkinter** library is included with most standard Python distributions, so no extra installations should be necessary.

### Running the Application

1.  **Save the Code:** Save the provided Python code into a file named, for example, `digital_clock.py`.

2.  **Execute:** Run the script from your terminal:

    ```bash
    python digital_clock.py
    ```

3.  **View the Clock:** A small window titled "Digital Clock" will open, displaying the current time and date, which updates every second.

## ⚙️ Code Breakdown

The core functionality is achieved with a few lines of Python and Tkinter:

* **`import tkinter as tk` and `from time import strftime`**: Imports the GUI toolkit and the time formatting function.
* **`root = tk.Tk()`**: Creates the main application window.
* **`def time():`**: This function is responsible for:
    1.  Formatting the current time and date using `strftime('%H:%M:%S %p \n %D')`.
    2.  Updating the text of the **`label`** widget using `label.config(text=string)`.
    3.  Scheduling itself to run again after **1000 milliseconds (1 second)** using `label.after(1000, time)`. This creates the real-time update loop.
* **`label = tk.Label(...)`**: Creates the display widget with custom styling:
    * `font=('calibri', 50, 'bold')`
    * `background='yellow'`
    * `foreground='black'`
* **`label.pack(anchor='center')`**: Packs the label into the window and centers it.
* **`time()`**: Calls the update function for the first time to start the clock.
* **`root.mainloop()`**: Starts the Tkinter event loop, keeping the window open and responsive.

## 📝 License

This project is open-source and available under the MIT License (or specify your chosen license).
