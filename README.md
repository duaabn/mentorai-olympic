# Olympic Data Analysis (2006-2016)

This project analyzes Olympic Games data from 2006 to 2016, covering both Summer and Winter Olympics. The analysis provides insights into athletes, medals, and sports trends using Python.

## Project Overview

The notebook includes the following analyses:

1. **Gold Medal Growth Analysis**  
   - Calculates the growth of gold medals for each team between 2008 and 2016.  
   - Visualizes the **top 10 teams** by growth percentage with a bar chart.

2. **Athlete Distribution Over the Years**  
   - Shows how the number of athletes changes across different years.  
   - Data is separated for **Summer** and **Winter Olympics**.  
   - Visualized using line plots.

3. **Gender Analysis**  
   - Computes the **male-to-female ratio** across Olympic years.  
   - Visualizes the trend over time to show gender balance.

4. **Sports Exclusivity Analysis**  
   - Identifies sports that are **exclusively male** or **exclusively female**.  
   - Visualizes the distribution using pie charts.

## Dataset

The full Olympic dataset (`athlete_events.csv`) is **not included** in this repository due to its large size.  

You can download it from Google Drive: [Download Link](https://drive.google.com/file/d/174PGPZ0-JmeusHJy02-8KlVlDhU9i1RP/view?usp=drive_link)  

```python
# Load dataset in Colab
import pandas as pd

df = pd.read_csv("https://drive.google.com/uc?id=174PGPZ0-JmeusHJy02-8KlVlDhU9i1RP")

