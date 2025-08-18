# 🗺️ Itinerary Optimization using the Traveling Salesperson Problem (TSP)

Ever wondered what's the most efficient way to visit a list of tourist spots in a city? This project provides an answer\! This notebook takes a list of tourist destinations in a specific Indonesian city, randomly selects a few, and calculates the shortest possible route to visit all of them.

It's a practical demonstration of solving the **Traveling Salesperson Problem (TSP)** using Google's powerful **OR-Tools** library.

-----

## ✨ How It Works

The notebook follows a simple, step-by-step process to find the best travel itinerary:

1.  **Data Loading**: Instead of using a static file, it dynamically downloads the latest "Indonesia Tourism Destination" dataset directly from **Kaggle Hub**.
2.  **City Filtering**: It filters the entire dataset to find all the available tourist locations within a specific `TARGET_CITY` (e.g., 'Bandung').
3.  **Sampling**: To keep the problem manageable and interesting, it takes a random sample (`SAMPLE_SIZE`) of these locations.
4.  **Distance Calculation**: It calculates the real-world distance (in meters) between every pair of locations in the sample using the Haversine formula, which works with latitude and longitude.
5.  **TSP Optimization**: The core of the project\! It feeds the distance matrix into the **OR-Tools TSP solver**, which finds the most efficient sequence of locations to visit.
6.  **Visualization**: Finally, it uses `matplotlib` to plot the locations and the optimized route on a map, making it easy to visualize the itinerary.

-----

## 🚀 Getting Started

You can run this project yourself\! Just follow these steps.

### Prerequisites

Make sure you have Python installed. You'll also need to install the following libraries. You can do this by running the first code cell in the notebook, or by using pip in your terminal:

```bash
pip install pandas haversine ortools matplotlib kagglehub
```

### Running the Notebook

1.  **Open the Notebook**: Launch the `tsp_itenary_optimization.ipynb` file in a Jupyter environment (like Jupyter Lab, Jupyter Notebook, or Google Colab).
2.  **Run the Cells**: Execute the cells in order from top to bottom.

### Tinkering with the code

Want to find a route for a different city or change the number of stops? It's easy\! Just modify these two variables in the second code cell:

```python
# Define our city and sample size
TARGET_CITY = 'Bandung' # <-- Change this to 'Jakarta', 'Yogyakarta', etc.
SAMPLE_SIZE = 10        # <-- Change the number of places to visit
```

-----

## 📊 Dataset

This project uses the **Indonesia Tourism Destination** dataset, created by an aprabowo on Kaggle. It contains a comprehensive list of tourist spots across Indonesia with details like category, city, latitude, and longitude.

The notebook downloads this dataset automatically using the `kagglehub` library. You can find the dataset [here](https://www.kaggle.com/datasets/aprabowo/indonesia-tourism-destination).
