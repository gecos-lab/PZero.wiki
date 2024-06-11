PZero code is developed with [PyCharm](https://www.jetbrains.com/pycharm/) and automatically formatted with [Black](https://black.readthedocs.io). To install the [Black Plugin](https://plugins.jetbrains.com/plugin/14321-blackconnect) in the pzero conda environment and in [PyCharm](https://www.jetbrains.com/pycharm/) follow these instructions.

First install black in the conda environment

```
conda activate pzero
conda install blackd
```

Then install the BlackConnect Plugin in PyCharm with File > Settings > Plugins > search "black connect" > Install.

![image](https://github.com/gecos-lab/PZero/assets/12087912/1b7c805a-d92a-42b9-983d-4088b86cc8db)

Then edited BlackConnect settings from File > Settings > Tools > BlackConnect as follows:

![248318924-baff79ce-bd19-422f-b307-e40dd0a9de79](https://github.com/gecos-lab/PZero/assets/12087912/a2409faa-c278-47b9-baba-9c830989d534)

Now you can find BlackConnect under Tools:

![248319152-a9523e08-339d-49eb-9e53-a805b8e66825](https://github.com/gecos-lab/PZero/assets/12087912/7cc09a4c-79ac-4ab1-98f5-9aa3ce619395)

You can use it to either reformat a selected section or all code in a file.