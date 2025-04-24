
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

### Step 1) Log into Streamlit

Use your Github account or another account to log into Streamlit.

### Step 2) Prepare the app code

In your github account, prepare a public repository, (ours is BAE305-SP25-StreamlitApp). In this repository, create a blank .py file called streamlit_app.py.

### Step 3) Use your preferred LLM to develop code

Feed your part 1 and part 2 work and prompt the LLM to write code for your Streamlit app. Debug until your website is working. Ensure that you create a requirements.txt file in the repository to list the necessary packages like Folium, Pandas, and Streamlit.

### Step 4) Deploy the page

Once your webpage is working as expected, ensure the app is published, the repository is public, and keep your github and streamlit page links.


# Results: 



## Part 1:

| **Goal**                                                     | **Model** | **Prompt**                                                                 |
|--------------------------------------------------------------|-----------|---------------------------------------------------------------------------|
| Filter CSV to only relevant data                             | GPT-4     | Parse through the first row of this CSV file to find the following information. We want to find the location name and then display longitude and latitude. We are developing code to do this for each site name. Each site is on its own respective row. Feel free to remove all of the empty or irrelevant columns other than the three mentioned |
| Request Python code to perform filtering                     | GPT-4     | We need python code that will do this process                            |
| Plot filtered CSV data on a map                              | GPT-4     | Next, we need to use this filtered work to pinpoint each location on a map |
| Combine filtering and plotting into one script               | GPT-4     | Combine all the code into one so we are not saving filtered work and then pulling it |
| Handle missing module errors (e.g., pandas)                  | GPT-4     | import pandas as pd ModuleNotFoundError: No module named 'pandas'        |
| Add automatic package installation                           | GPT-4     | Can we add an if statement to install those if they are not already      |
| Fix `station.csv` FileNotFoundError                          | GPT-4     | FileNotFoundError: [Errno 2] No such file or directory: 'station.csv'    |
| Debug VS Code environment and module path issue              | GPT-4     | Debug the following error                                                                 |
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

## Part 2:

| **Goal**                                                      | **Model** | **Prompt**                                                                                              |
|---------------------------------------------------------------|-----------|----------------------------------------------------------------------------------------------------------|
| Load and examine headers in time-series water quality CSV     | GPT-4     | The following work will be for part 2 of our project. We would like to use a similar code to the previous one. Our new parameters are to filter for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time. First look through the CSV file to find the appropriate headers, and then generate python code to plot the relevant information |
| Clarify plotting library preference                           | GPT-4     | Let's use a matplotlib window                                                                            |
| Fix error from non-string values in CharacteristicName column | GPT-4     | TypeError: 'value' must be an instance of str or bytes, not a float                                      |
| Request full code with fix included                           | GPT-4     | Append to the whole code                                                                                 |
| Diagnose missing data points in Arsenic line plot             | GPT-4     | It seems there is data loss. We are only getting 3 output lines for arsenic instead of the numerous ones like in the CSV file. Where are we losing values? |
| Add diagnostic output to check where values are dropped       | GPT-4     | Yes, append to whole code                                                                                |
| Confirm scope of characteristic filtering                     | GPT-4     | Are you checking only Arsenic or are you checking all characteristics                                   |
| Request Y-axis unit labels                                    | GPT-4     | The y axis is not properly displaying what units the measurements are in, can we do that as well?       |
| Ask to include units in plot automatically                   | GPT-4     | Just list that there are multiple units if that is the case. Let's show the whole code now              |
| Request list of available characteristics before prompt       | GPT-4     | During the prompt asking which grid to make, can you list all the types possible?                       |
| Resolve NameError due to premature variable reference         | GPT-4     | NameError: name 'df' is not defined                                                                      |
| Fix jumpy line appearance with markers                        | GPT-4     | It looks like the dates are throwing off data points maybe. The lines jump at some x values instead of making straight connected lines |
| Add markers to plot                                           | GPT-4     | Add markers and update code                                                                              |
| Request ability to plot two characteristics together          | GPT-4     | Can we now plot two different characteristics at the same time                                           |
| Confirm filter should only include overlapping sites          | GPT-4     | Only overlapping                                                                                         |
| Request final script with dual Y-axes and shared X-axis       | GPT-4     | Add markers and update code                                                                              |

Our final code is seen below:

```c++
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
import numpy as np

def plot_two_usgs_characteristics(file_path):
    # Load data
    df = pd.read_csv(file_path, parse_dates=['ActivityStartDate'], infer_datetime_format=True)

    # Convert measurement values to float
    df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')

    # Drop incomplete rows
    df = df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue', 'CharacteristicName', 'MonitoringLocationIdentifier'])

    # Get list of available characteristics
    characteristics = sorted(df['CharacteristicName'].unique())

    # Show options
    print("Available Water Quality Characteristics:\n")
    for idx, char in enumerate(characteristics, 1):
        print(f"{idx}. {char}")

    # Get user choices
    try:
        choice1 = int(input("\nEnter the number of the FIRST characteristic you'd like to plot: "))
        choice2 = int(input("Enter the number of the SECOND characteristic you'd like to plot: "))

        if choice1 == choice2 or not (1 <= choice1 <= len(characteristics)) or not (1 <= choice2 <= len(characteristics)):
            print("Invalid or duplicate selections.")
            return

        char1 = characteristics[choice1 - 1]
        char2 = characteristics[choice2 - 1]
    except ValueError:
        print("Invalid input. Please enter numeric values.")
        return

    # Filter datasets
    df1 = df[df['CharacteristicName'] == char1]
    df2 = df[df['CharacteristicName'] == char2]

    if df1.empty or df2.empty:
        print(f"No data found for one or both selected characteristics: {char1}, {char2}")
        return

    # Create plot
    fig, ax1 = plt.subplots(figsize=(12, 6))

    # Plot first characteristic
    for site, site_df in df1.groupby('MonitoringLocationIdentifier'):
        site_df = site_df.sort_values('ActivityStartDate')
        ax1.plot(site_df['ActivityStartDate'], site_df['ResultMeasureValue'], label=f'{site} ({char1})', linestyle='-')

    ax1.set_xlabel('Date')
    ax1.set_ylabel(f'{char1}', color='tab:blue')
    ax1.tick_params(axis='y', labelcolor='tab:blue')
    ax1.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m'))
    ax1.xaxis.set_major_locator(mdates.MonthLocator(interval=3))
    ax1.grid(True, which='both', linestyle='--', linewidth=0.5)

    # Y-axis ticks for first axis
    y_min1, y_max1 = df1['ResultMeasureValue'].min(), df1['ResultMeasureValue'].max()
    ax1.set_yticks(np.linspace(y_min1, y_max1, num=6))

    # Plot second characteristic on secondary axis
    ax2 = ax1.twinx()
    for site, site_df in df2.groupby('MonitoringLocationIdentifier'):
        site_df = site_df.sort_values('ActivityStartDate')
        ax2.plot(site_df['ActivityStartDate'], site_df['ResultMeasureValue'], label=f'{site} ({char2})', linestyle='--')

    ax2.set_ylabel(f'{char2}', color='tab:red')
    ax2.tick_params(axis='y', labelcolor='tab:red')

    y_min2, y_max2 = df2['ResultMeasureValue'].min(), df2['ResultMeasureValue'].max()
    ax2.set_yticks(np.linspace(y_min2, y_max2, num=6))

    # Merge legends from both axes
    lines1, labels1 = ax1.get_legend_handles_labels()
    lines2, labels2 = ax2.get_legend_handles_labels()
    plt.legend(lines1 + lines2, labels1 + labels2, title='Site (Characteristic)', bbox_to_anchor=(1.10, 1), loc='upper left')

    # Final layout
    plt.title(f'{char1} and {char2} Over Time by Site')
    plt.xticks(rotation=45)
    fig.tight_layout()
    plt.show()

plot_two_usgs_characteristics("narrowresult.csv")
```

## Part 3:

| **Goal**                                                                 | **Model** | **Prompt**                                                                                                                                       |
|--------------------------------------------------------------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| State intention to deploy via Streamlit.io with GitHub integration      | GPT-4     | I am going to use Streamlit.io to deploy an app from github. I want to include code to produce outputs with the following constraints: In this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. The app deployed is using python |

[Final App Link](https://bae305-sp25-lab10-app.streamlit.app) ([https://bae305-sp25-lab10-app.streamlit.app](https://bae305-sp25-lab10-app.streamlit.app))

Here is the GitHub for the launched app: https://github.com/bean-lin/BAE305-SP25-StreamlitApp

# Discussion: 

While there are clear advantages to using LLMs, the increasing reliance on AI also raises important ethical and professional questions. Using LLMs may reduce the development of traditional coding skills and conceptual understanding. This can become a major problem, especially in new engineers who have not developed coding background. Furthermore, the training and resource usage of LLMs can have a major impact in energy usage and illegal data usage. This tradeoff of benefits and detriments for LLMs is important to note, especially when it comes to producing work with high integrity and confidence.

### Part 1

The first part of the lab focused on using AI to generate code that could extract and visualize geographic data from a CSV file. After we noted the structure of the given station.csv file, we prompted an AI model to filter the relevant columns and plot each monitoring location on a map using the python Folium library. This part went smoothly because we provided the model with specific header names and file details. Our LLM prompts were also goal focused and clear, significantly reduced debugging time. It is worth noting that the code only useful for these specific header names, so it must follow the same format.

### Part 2

For many combinations of dual y-axis graphs, the resulting graph would be incredibly busy with overlapping data points, making the graph difficult to interpret. To address this, we filtered out graphs to only display series from sites that that had data for both queried characteristics. Furthermore, we used a user prompt method for this code to properly select the right CSV files and sample types. We also removed the empty characteristics to avoid ghosting or needless addition of samples.

### Part 3

The final part brought all previous efforts into a streamlined web interface using Streamlit. The AI utilized our two parts of code and combined the file uploading, location mapping, and dual-axis plotting into a single app. It also integrated some filters like dates and concentrations to provide a simple environment for data visualization. Then we deployed the code to Streamlit.io to launch a user-accessible tool on a web interface.

# Conclusion: 
This lab demonstrated how AI-powered tools like ChatGPT can streamline the process of data analysis, visualization, and app development. Through our use of clear and goal oriented prompts, we were able to generate functional Python code that parsed large datasets, displayed results on maps and charts, and culminated in an interactive Streamlit application.

Overall, AI can be a strong assistant for optimizing workflow and efficiency, but it must be used in a responsible way. An engineer should still be able to check their work and understand if it is ethical, safe, and clear.