# How to run tests with pytest

[Pytest](https://docs.pytest.org/en/7.3.x/index.html) is a framework for testing Python code, it requires Python 3.7+ or PyPy3.


***

### Note: 
If you have already installed on your OS ```pytest``` and activated Pzero's conda environment you can skip the Installation step, go here to the [Testing step](https://github.com/andrea-bistacchi/PZero/wiki/How-to-test-PZero#testing-manually)!

***

## Installation:

1. Based on your environment/package manager install pytest inside your terminal:

   ```
    conda/pip install pytest
   ```

2. Check if pytest is installed: 

   ```
    pytest --version
     -> pytest 7.3.1
   ```


***


## Testing manually:

1. Go inside PZero's folder (***not*** pzero lowercase) from the terminal:

   ```
    cd C:\_path_to_PZero_folder
   ```

2. Run pytest for testing all the tests inside PZero:

   ```
    pytest
   ```

3. Running a single test:

   * go inside "tests" folder:

      ```
      cd tests
      ```

   * run the specific test (instead of ***test_example.py*** insert your test's name file):

      ```
      pytest -q test_example.py
      ```


4. Optional commands:

   * running pytest and get the test coverage:

      ```
      pytest --cov
      ```
  
   * running pytest and get all the fixtures for each test:

      ```
      pytest --fixtures
      ```
   * if you want to see how to run pytest in other ways see the [official docs](https://docs.pytest.org/en/7.1.x/how-to/usage.html#other-ways-of-calling-pytest)

