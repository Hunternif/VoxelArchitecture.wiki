# 05/19/2021 Grand castle recursive turret
Towers now have recursive turrets. For now placement is directly copied from Zivbot's code.

![](https://drive.google.com/uc?id=1Rr0z0yqiKybvARmuXwDc5f6o2RruNDQJ)

# 05/10/2021 Grand castle tower, animation
Inspired by Zivbot's [Grand Castle Generator](https://www.thingiverse.com/thing:1682427), I'm trying to replicate his approach. So far I've copied his tower designs. Also implemented animation.

![](https://drive.google.com/uc?id=1oqBHxakVL4OZP_8bPHoMnYN5HHavThg8)

# 10/30/2019 Castle walls
After detecting a mountain top, I put towers around it and connect them with walls.

![](https://drive.google.com/uc?id=15OYIxY-KUq-rhtrz4bbfTYVJj1N6zP6M)

# 10/28/2019 Detecting mountains p.2
After some adjustment, mountains are detected with separate parts "top", "slope" and "perimeter". The tops of mountains are limited by height difference from average, this helps to separate distinct levels of height within a large mountain range.

![](https://drive.google.com/uc?id=1JNJaj4WfWAuTSjhr9k52AIJp7zLCAsJ-)


# 10/23/2019 Detecting mountains in a world
Heightmaps produced by the nifty "Radar" item. Need to improve the detection algorithm so that it captures more of the mountain, and doesn't think that flat land is a mountain.

![](https://drive.google.com/uc?id=1btI3lCUf-kXWyizOoTy2GIIN-ZrXC9ry)


# 10/09/2019 Snapshot tests
![](https://drive.google.com/uc?id=15ZN2S97nXOrfoDkjfQLlGWKsTc0NLjtP)


# 10/08/2019 Starting to work on that castle
It's not necessary to constrain the volume of the room after you've cleared the space. This way I can have the foundation stretch all the way down until it reaches the ground.
Also writing code in the beautiful Kotlin now!

![](https://drive.google.com/uc?id=1VkRW17dYlzsk3C77ncX9YCgwlpHZWoGd)


# 12/02/2015 Random Maze
Testing random corridors connecting to each other. Branch corridors are added with some probability, and often cascade into infinity.

[![Video demo on YouTube](https://img.youtube.com/vi/7t_LRqUyUAk/0.jpg)](https://www.youtube.com/watch?v=7t_LRqUyUAk)


# 12/01/2014 Boxes of Boxes
Initial tests to see if a grid of random-sized boxes would connect correctly, revealed issues with misalignment of walls and "empty air" (the blocks that are excavated prior to building a room) between them.

![](https://drive.google.com/uc?id=1eF114Kdkn8hfSxA8g0hqk7Z8YJvEjl-O)