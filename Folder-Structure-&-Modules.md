# configuration
- `linear_regression_config.yaml` - Configurations for the notebooks in `notebooks/linear_regression`
- `test_config.yaml` - Configurations for PyTest tests

# data
## raw
- `tunnel.csv` - Dataset of number of vehicles transiting per date
- `flu_trends.csv` - Dataset containing data about Flu Visits
- `us_retail_sales.csv` - Dataset containing data about Retail Sales in the US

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

## model_training
### model_training.py
- `BoostedHybridModel` - The class implements a Boosted Hybrid Model for Time Series Forecasting

# tests
## conftest.py
- `fixture_data_config` - Fixture for a Dictionary test data config with structure
- `fixture_exception_data_config` - Fixture for a Dictionary test exception data config with structure
- `fixture_test_boosted_hybrid_model_data` - Fixture for Pandas DataFrame test data for a Boosted Hybrid Model
- `fixture_test_boosted_hybrid_model` - Fixture for an object of class src.model_training.model_training.BoostedHybridModel

## test_general_utils.py
- `test_read_configuration` - Test the function src.general_utils.general_utils.read_configuration by reading test configuration entries
- `test_read_configuration_exceptions` - Test the exceptions to the function src.general_utils.general_utils.read_configuration
- `test_build_path_from_list` - Test the function src.general_utils.general_utils.build_path_from_list by comparing built absolute path with the expected one
- `test_read_data_from_config` - Test the function src.general_utils.general_utils.read_data_from_config by reading test data entries from config file
- `test_read_data_from_config_exceptions` - Test the exceptions to the function src.general_utils.general_utils.read_data_from_config

## test_logging_module.py
- `test_get_logger` - Test the function src.logging_module.logging_module.get_logger
- `test_get_logger_exceptions` - Test the exceptions trigger by the function src.logging_module.logging_module.get_logger