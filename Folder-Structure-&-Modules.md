# configuration
- `linear_regression_config.yaml` - Configurations for the notebooks in `notebooks/linear_regression`
- `test_config.yaml` - Configurations for PyTest tests

# data
## raw
- `tunnel.csv` - Dataset of number of vehicles transiting per date

## test
- `test_data.csv` - Dataset for PyTest tests

# Notebooks
## linear_regression
- `kaggle_tunnel_data.ipynb` - Develop a Linear Regression model for Time Series Forecast over the tunnel dataset

# src
## general_utils
### general_utils.py
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder
- `build_path_from_list` - Build absolute `pathlib.Path` from relative path list from project root
- `read_data_from_config` - Read data as a Panda DataFrame from a dictionary configuration with structure

## logging_module
### logging_module.py
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml` - Configurations for the function `src/logging_module/logging_module.get_logger`