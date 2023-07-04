# Game Architecture

![image](https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/25855114/52ab49f3-281d-4e6e-b797-497adf1bf875)

The primary architecture of the game is focused around "Managers" which are Singleton classes adapted to Unity. Most of the content in the game excluding the data objects are all single use, resulting in the many manager classes. These managers are represented by the top row with many classes.

The classes below managers are the data structure classes. There is currently only one custom data structure used for the game and is a data structure for handling of chronological events.

The bottom row depicts all the data objects which are used by the managers for the game loop.

# (Cloud) Architecture

Previously the game architecture looked like this:

![image](https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/25855114/8c57b6e2-a0b9-4800-8fc2-1fd05e9b6ea1)

However, it was too complicated for the use case of the game. The mixture of 2- and 3-tiered architecture makes it hard to debug the code and also increases the amount of maintenance required for the code.

In order to better facilitate meeting the requirements of intelligently serving events (so that conflicts occur), event generation was moved from the cloud back to the players device. It was also decided that requiring an internet connection to play was a negative consequence which further encouraged moving code back into the local device. Going forward, the architecture is expected to look as follows:

![image](https://github.com/UO-DFM/SimCityOttawa-Documentation/assets/25855114/8ec575b4-7744-48d6-963a-f9069d5d207e)
