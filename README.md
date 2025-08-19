# Copilot_Chart-Visualizer
A GitHub repository for a Copilot Studio agent that transforms queries into data-driven visual charts.

This Copilot Studio agent helps users generate Pie, Bar, and Line charts instantly from dataset queries. It integrates with Power Automate to fetch live data (e.g., SharePoint or other sources), parses the results, and dynamically builds chart image URLs. Users simply choose the chart type, and the agent delivers a visual along with key values like Aqueous and Organic. Designed for scalability, it handles large datasets efficiently and ensures a smooth, no-code experience for data visualization.
<br/><br/><br/>

## Working Demo


https://github.com/user-attachments/assets/20e9c2fa-65d6-43c6-b56d-b92188beb49f

<br />


This agent guides users through generating Pie, Bar, or Line charts from their data. It begins by prompting the user to enter time window (7, 14, 30 days) and then it ask user to select a chart type and initializes required variables. 
Next, it calls a Power Automate flow to fetch records (e.g., from SharePoint), then parses and stores the output values such as Aqueous and Organic. 
Based on the user’s selection, the agent assigns the correct chart type and dynamically builds a chart image URL. 
Finally, it returns the chart with the extracted data and ends the conversation.
