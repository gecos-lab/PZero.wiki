# How to run tests with pytest

[Pytest](https://docs.pytest.org/en/stable/index.html) is a framework for testing Python code, it requires Python 3.7+ or PyPy3.


***

### Notes: 
If you have already installed on your OS ```pytest``` and activated Pzero's conda environment you can skip the Installation step, go here to the [Testing step](https://github.com/andrea-bistacchi/PZero/wiki/How-to-test-PZero#testing-manually)!

If you want to create tests and you have already installed pytest, go [here](https://github.com/andrea-bistacchi/PZero/wiki/How-to-test-PZero#guidelines-for-creating-a-test-with-pytest):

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

2. Run pytest for testing all the tests inside PZero's folder (this can be applied to every folder containing a set of tests):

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
   * if you want to see how to run pytest in other ways see the [official docs](https://docs.pytest.org/en/stable/how-to/usage.html#other-ways-of-calling-pytest)


***


## Guidelines for creating a test with pytest:

* All the test files names need to start with the word '_test_',
for example some of the tests inside the folder 'test_collections' are:

   ```
   test_background_collection.py
   test_boundary_collection.py
   test_dom_collection.py
   ...
   ```

* All the tests structure need to reflect the structure of the project architecture. For example, we have a '_collections_' folder in '_pzero_' and that needs to be reflected inside the '_tests_' folder with a '_test_collections_' folder :

```
      collections                                              test_collections
          background_collection.py                                 test_background_collection.py
          boundary_collection.py               <------>            test_boundary_collection.py
          dom_collection.py                                        test_dom_collection.py
          ...                                                      ...
```


* Like testing files, the testing methods and classes need to start with the word '_test_' because pytest runs all the files, classes and methods starting with '_test_':

   ```
   class TestBoundaryCollection:

      def test_add_entity_from_dict(self):
        # this function will be called by pytest
        assert ...

      def example_function(self):
        # this function will never be called by pytest (unless it's called by test_add_entity_from_dict() or another testing method)
        return ...

   ```

* Like testing files, the testing methods and classes need to start with the word '_test_' because pytest runs all the files, classes and methods starting with '_test_':

   ```
   class TestBoundaryCollection:

      def test_add_entity_from_dict(self):
        # this function will be called by pytest
        assert ...

      def example_function(self):
        # this function will never be called by pytest (unless it's called by test_add_entity_from_dict() or another testing method)
        return ...

   ```

* You can use the ***assert*** statement to verify test expectations, in the following test example we add an entity inside a dictionary, then we check if the number of entities is one and if the entity uid inserted is in the uids of the collection. 
The ***assert*** keyword lets you test if a condition in your code returns True, if not, the program will raise an AssertionError:

   ```
    def test_add_entity_from_dict(self):
        # add an entity inside the collection dictionary
        collection.add_entity_from_dict(entity)

        # check if the entities number is equal to the add_entity calls
        assert collection.get_number_of_entities() == 1
        
        # check if the uid inserted is in the uids of the collection
        assert entity['uid'] in collection.get_uids()
   ```


* When you need to test a method or a class using PyQt you need to:

   1. import pytest at the beginning of the test file:
       ```
           import pytest
       ```
   2. add the fixture annotation before a method and qtbot inside that method:
       ```
           @pytest.fixture
           def test_shown_table(self, qtbot):
       ```
   3. sometimes on your local machine the tests don't run if we have the fixture annotation for qtbot, in that case, you can comment it but ***remember*** to uncomment it before pushing it to GitHub, because the annotation it's needed when running GitHub Actions:
       ```
           # @pytest.fixture
           def test_shown_table(self, qtbot):
       ```


* If you need to skip a test you can use this annotation:

      
       @pytest.mark.skip(reason="ViewMap has no attribute 'entity_remove_selected")
       def test_initialize_menu_tools(self, qtbot):


***


## Automatic Testing/Continuous Integration:
TODO

