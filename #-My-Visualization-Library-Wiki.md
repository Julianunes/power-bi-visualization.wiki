# Overview

Welcome to the **My Visualization Library** wiki! This library is designed to simplify the creation of data visualizations in Python, specifically tailored for integration with Power BI. It uses a modular approach with classes and objects to provide reusable and maintainable code for data visualization tasks.

## Project Roadmap

### Phase 1: Initial Release
- Implement core modules: `loader`, `filter`, `visualizer`, and `factory`.
- Enable basic visualizations like age distribution and cholesterol check comparisons.

### Phase 2: Feature Expansion
- Add support for more complex visualizations.
- Enhance filtering capabilities.
- Improve documentation and examples.

### Phase 3: Optimization
- Refactor code for performance improvements.
- Expand test coverage.

## Current Status

The library is in its initial release phase. It includes basic functionality for loading datasets, filtering specific data, and generating visualizations. The core modules are functional and can be used directly in Power BI.

## Getting Started

### Installation

## Install the library via pip:

# pip install my-visualization-lib==1.0


### Usage

1. **Import the library in your Python script**:

    # from my_visualization_lib import VisualizationFactory


2. **Load your dataset and create visualizations**:

    #factory = VisualizationFactory(dataset)
    #factory.create_age_distribution_visualization()
    #factory.create_cholesterol_comparison_visualization()


## Modules

### DatasetLoader
Handles loading and initial setup of the dataset.

### DataFilter
Applies various filters to the dataset, such as selecting diabetic patients or those with high cholesterol.

### Visualizer
Contains methods for generating different types of plots and charts.

### VisualizationFactory
Integrates the loader, filter, and visualizer to streamline the creation of visualizations.

## Contributing

We welcome contributions! Please fork the repository, create a feature branch, and submit a pull request. Ensure your code follows our style guidelines and includes appropriate tests.


Thank you for using My Visualization Library! For any questions or support, please open an issue on GitHub or contact us directly.