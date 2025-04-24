
# Lab Report 10: Python and AI: Surrender your Data to our future AI Helpers

* Benjamin Lin
* Avis Chen

  04/23/2025

# Lab Summary

In this lab we learned how to use an AI language learning model to generate code. The code we generated heavily utilized external Python libraries such as PANDAS, NumPy, and Folium to manipulate and organize large amounts of data from external files. This lab culminated with the development of a Streamlit app that utilized AI generated code to run the back-end of a website. Throughout this process, we became familiar with debugging AI generated code and the intricacies of prompt generation.

# Methods/Tests: 

_Objective: Familiarize yourself with AI prompt manipulation and code generation._

This lab will require the following equipment:

•	A Computer running a python code editor (Visual Studio Code) and a browser with ChatGPT access.

## Part 1: Map it

### Step 1) Download and examine station.csv

Before getting started with AI, download the file station.csv provided by your lab instructor. This file can also be sourced from the United States Geological Survey website, [usgs.gov](usgs.gov). 

Open the file in Excel (or an equivalent program) and examine the data. Take note of the names of headers and the types of data values listed in the document. Understanding the structure of the file will allow you to be direct and precise when you prompt the AI model. 


### Step 2) Prompt an AI LLM to generate a Python program

Once you are familiar with the dataset and understand what to ask for, query an AI language learning model (in our case Chat GPT 4) to write a program that will open station.csv, filter the database for named site locations, and display the information of each site without repetition. Record every prompt that you use.

If you are not using a model that supports file uploads, it is important to provide the model with exact details about the database. Include the name of each header that needs inspecting, if the file is arranged vertically or horizontally, and the method by which data should be displayed. Requiring the AI to generate code that uses the PANDAS and Tkinter libraries may minimize the amount of back and forth debugging needed to get the code to function. 

### Step 3) Prompt the AI LLM to generate a map displaying the data from station.csv

Continue the conversation that generated the code from the previous step and prompt the AI to display the data on a map. This will require each site to by identified by it's latitudinal and longitudinal coordinates, which are included in the .csv file. If the code it provides does not display on a real map, require the model to use the Python library Folium to generate an interactive map.  

## Part 2: What's Trending

### Step 1) Download and inspect narrowresults.csv

As was done in part 1, download and view the contents of the file narrowresults.csv.

### Step 2) Generate Python code that graphs the contents of the narrowresults.csv

Prompt the AI LLM for Python code that displays the contents of the file on a line graph. Each site should be it's own series on the graph, notated by a unique color. The x and y axes should be intelligible and organized with the x-axis representing time and the y-axis representing one type of data from the document. The AI may need to be directly prompted to treat data values as floats instead of strings in order to de-clutter the axes. 

### Step 3) Modify the code to display two type of data at once

Continuing the conversation from the previous step, prompt the AI model to modify the existing code to display a dual y-axis plot. 

## Part 3: Streamlit


# Results: 



## Part 1:

| **Goal**                                                     | **Model** | **Prompt**                                                                 |
|--------------------------------------------------------------|-----------|---------------------------------------------------------------------------|
| Filter CSV to only relevant data                             | GPT-4     | Parse through the first row of this CSV file to find the following info… |
| Request Python code to perform filtering                     | GPT-4     | We need python code that will do this process                            |
| Plot filtered CSV data on a map                              | GPT-4     | Next, we need to use this filtered work to pinpoint each location on a map |
| Combine filtering and plotting into one script               | GPT-4     | Combine all the code into one so we are not saving filtered work and then pulling it |
| Handle missing module errors (e.g., pandas)                  | GPT-4     | `import pandas as pd` ModuleNotFoundError: No module named 'pandas'      |
| Add automatic package installation                           | GPT-4     | Can we add an if statement to install those if they are not already      |
| Fix `station.csv` FileNotFoundError                          | GPT-4     | FileNotFoundError: [Errno 2] No such file or directory: 'station.csv'    |
| Debug VS Code environment and module path issue              | GPT-4     | Debug the following error…                                               |
| Replace hardcoded filename with file selection dialog        | GPT-4     | Instead of auto sensing for the correct csv file, open a path selection prompt. Also, automatically open the map in browser |

Our final code is as follows
```c++
import subprocess
import sys

# Auto-install packages if missing
def install_if_needed(package):
    try:
        __import__(package)
    except ImportError:
        print(f"Installing {package}...")
        subprocess.check_call([sys.executable, "-m", "pip", "install", package])

install_if_needed("pandas")
install_if_needed("folium")

import pandas as pd
import folium
import webbrowser
from tkinter import Tk
from tkinter.filedialog import askopenfilename

# Open file dialog to select CSV
Tk().withdraw()  # Hide the root window
csv_path = askopenfilename(title="Select station CSV file", filetypes=[("CSV files", "*.csv")])

if not csv_path:
    print("No file selected. Exiting.")
    sys.exit()

# Load and filter the data
df = pd.read_csv(csv_path)
df_filtered = df[["MonitoringLocationName", "LongitudeMeasure", "LatitudeMeasure"]]

# Center map on average coordinates
avg_lat = df_filtered["LatitudeMeasure"].mean()
avg_lon = df_filtered["LongitudeMeasure"].mean()
m = folium.Map(location=[avg_lat, avg_lon], zoom_start=7)

# Add site markers
for _, row in df_filtered.iterrows():
    folium.Marker(
        location=[row["LatitudeMeasure"], row["LongitudeMeasure"]],
        popup=row["MonitoringLocationName"],
        icon=folium.Icon(color="blue", icon="info-sign")
    ).add_to(m)

# Save and open the map
output_path = "station_map.html"
m.save(output_path)
print(f"Map saved to {output_path}")
webbrowser.open(output_path)
```

## Part 2 (Ben):

| **Goal**                                                      | **Model** | **Prompt**                                                                                              |
|---------------------------------------------------------------|-----------|----------------------------------------------------------------------------------------------------------|
| Load and examine headers in time-series water quality CSV     | GPT-4     | First look through the CSV file to find the appropriate headers, and then generate python code…         |
| Clarify plotting library preference                           | GPT-4     | Let's use a matplotlib window                                                                            |
| Fix error from non-string values in CharacteristicName column | GPT-4     | TypeError: 'value' must be an instance of str or bytes, not a float                                      |
| Request full code with fix included                           | GPT-4     | Append to the whole code                                                                                 |
| Diagnose missing data points in Arsenic line plot             | GPT-4     | It seems there is data loss. We are only getting 3 output lines for arsenic instead…                    |
| Add diagnostic output to check where values are dropped       | GPT-4     | Yes, append to whole code                                                                                |
| Confirm scope of characteristic filtering                     | GPT-4     | Are you checking only Arsenic or are you checking all characteristics                                   |
| Request Y-axis unit labels                                    | GPT-4     | The y axis is not properly displaying what units the measurements are in…                               |
| Ask to include units in plot automatically                   | GPT-4     | Just list that there are multiple units if that is the case. Let's show the whole code now              |
| Request list of available characteristics before prompt       | GPT-4     | During the prompt asking which grid to make, can you list all the types possible?                       |
| Resolve NameError due to premature variable reference         | GPT-4     | NameError: name 'df' is not defined                                                                      |
| Fix jumpy line appearance with markers                        | GPT-4     | It looks like the dates are throwing off data points maybe. The lines jump at some x values…            |
| Add markers to plot                                           | GPT-4     | Add markers and update code                                                                              |
| Request ability to plot two characteristics together          | GPT-4     | Can we now plot two different characteristics at the same time                                           |
| Confirm filter should only include overlapping sites          | GPT-4     | Only overlapping                                                                                         |
| Request final script with dual Y-axes and shared X-axis       | GPT-4     | Add markers and update code                                                                              |

## Part 2 (Avis):

| Goal                                                                 | Model   | Prompt                                                                                                                                                                                                                                                                               |
|----------------------------------------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Load a USGS .csv file using Pandas, filter by characteristic, and plot results by site over time.        | GPT-4-turbo | Hello, ChatGPT. I have a .cvs file from USGS titled "narrowresult.csv" that I need to access data from using Python. Could you write a function in Python that utilizes PANDAS to database, filter for a desired water quality characteristic, and plot the results? Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time. |
| Automatically detect all available characteristics and let the user select which to plot.                | GPT-4-turbo | Please auto-detect which characteristics are available in the file and modify the code to allow the user to select which characteristic to display on the line plot.                                                                           |
| Modify the code to use a dropdown menu for characteristic selection (Jupyter-compatible).                | GPT-4-turbo | A version with dropdown input would be great! Also, I noticed that the y-axis was not organized and labels were overlapping with one another. Could you update the code to plot all values on clean looking, unified axes?                     |
| Modify the code to work in Visual Studio Code with text input instead of dropdowns.                     | GPT-4-turbo | The code you provided runs but does not create a dropdown window. Could you rewrite it in a way that is compatible with the application Visual Studio Code?                                                                                     |
| Fix the y-axis to treat data as floats and reduce clutter with well-formatted ticks.                    | GPT-4-turbo | Great! The user input works. However, the y-axis is still cluttered an disorganized. Try handling characteristic data as floats instead of string and formatting the y-axis with a limited number of lines.                                     |
| Allow the user to select two characteristics to plot on the same chart, with dual y-axes.               | GPT-4-turbo | Fantastic! Could you modify the code such that the user can provide two characteristics to plot at the same time?                                                                                                                              |

## Part 3

| **Goal**                                                                 | **Model** | **Prompt**                                                                                                                                       |
|--------------------------------------------------------------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Build a Streamlit app to upload, filter, and visualize contaminants     | GPT-4     | In this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2…                      |
| Request full Streamlit code with filtering and mapping                  | GPT-4     | (continued from above)                                                                                                                           |
| Ask for a summary of this new Streamlit-related conversation            | GPT-4     | Summarize the part 2 conversation in the same format as before                                                                                   |
| State intention to deploy via Streamlit.io with GitHub integration      | GPT-4     | I am going to use Streamlit.io to deploy an app from github…                                                                                     |
| Confirm data filtering logic should use overlapping sites only          | GPT-4     | Only overlapping                                                                                                                                 |
| Request to show two different characteristics on a single plot          | GPT-4     | Can we now plot two different characteristics at the same time                                                                                   |
| Ask for complete final dual-axis plotting script                        | GPT-4     | Add markers and update code                                                                                                                      |

[Final App Link](https://bae305-sp25-lab10-app.streamlit.app) ([https://bae305-sp25-lab10-app.streamlit.app](https://bae305-sp25-lab10-app.streamlit.app))

Here is the GitHub for the launched app: https://github.com/bean-lin/BAE305-SP25-StreamlitApp

# Discussion: 

### Part 1


### Part 2

For many combinations of dual y-axis graphs, the resulting graph would be incredibly busy with overlapping data points, making the graph difficult to interpret. To address this, we filtered out graphs to only display series from sites that that had data for both queried characteristics. 

### Part 3




## Discussion Question:





# Conclusion: 
